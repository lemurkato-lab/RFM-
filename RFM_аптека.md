**RFM-АНАЛИЗ клиентской базы аптечной сети**

Итоговый проект по SQL и продуктовой аналитике

Подготовлено на основе файла **bonuscheques\_202611301742.csv**.

Цель проекта \- разделить клиентские карты аптечной сети на группы по давности, частоте и сумме покупок, а затем предложить разные сценарии SMS-коммуникации.

Расчёты выполнены на уровне карты по полю card. В SQL для расчёта используются поля **datetime**, **doc\_id** и **summ\_with\_disc**; остальные поля сохранены для возможного расширения анализа.

Итоговый скрипт выводит детальную таблицу клиентов, это станет базой для персонализированной рассылки.

```sql
WITH params AS (
    SELECT
        (MAX(datetime)::date + INTERVAL '1 day')::date AS analysis_date
    FROM bonuscheques
    WHERE card ~ '^[0-9]{13}$'
),
client_metrics AS (
    SELECT
        b.card,
        MAX(b.datetime)::date                        AS last_purchase,
        p.analysis_date - MAX(b.datetime)::date      AS recency_days,
        COUNT(DISTINCT b.doc_id)                     AS frequency,
        SUM(b.summ_with_disc)                        AS monetary
    FROM bonuscheques b
    CROSS JOIN params p
    WHERE b.card IS NOT NULL
      AND b.card ~ '^[0-9]{13}$'
    GROUP BY b.card, p.analysis_date
),
rfm_scores AS (
    SELECT
        *,
        NTILE(5) OVER (ORDER BY recency_days DESC) AS r,
            CASE
            WHEN frequency = 1 THEN 1
            WHEN frequency = 2 THEN 2
            WHEN frequency = 3 THEN 3
            WHEN frequency BETWEEN 4 AND 216 THEN 4
            ELSE 5
        END AS f,
        NTILE(5) OVER (ORDER BY monetary ASC) AS m
    FROM client_metrics
),
segmented AS (
    SELECT
        *,
        CASE
            WHEN r >= 3 AND f >= 4 AND m >= 3
                THEN 'Ценные'
            WHEN m >= 4 AND (r <= 2 OR f <= 3)
                THEN 'Ценные под риском'
            WHEN f = 1 AND r >= 4
                THEN 'Новички'
            WHEN r >= 4 AND f <= 3 AND m >= 3
                THEN 'Перспективные'
            WHEN r <= 2 AND f >= 3
                THEN 'Требуют внимания'
            WHEN r <= 2 AND f = 1 AND m <= 2
                THEN 'Потерянные'
            ELSE 'Разовые / средние'
        END AS segment
    FROM rfm_scores
)
SELECT * FROM segmented;
```

### **1\. `params` – дата анализа**

Считает **дату, на которую рассчитывается recency**: берёт максимальную дату покупки в данных, прибавляет 1 день (чтобы у самых свежих клиентов recency не был равен 0).

### **2\. `client_metrics` – R, F, M по каждому клиенту**

Агрегирует данные по карте: дату последней покупки, **recency** (дней с последней покупки), **frequency** (уникальных чеков), **monetary** (сумма покупок). Дубли чеков (`doc_id`) не считаются дважды. Исключены карты, у которых card соответствует формату UUID (например, 1cec966b-7e5e-45a2-b86c-4b3a468cbeb9): 3 468 идентификаторов и 17 411 строк.

### **3\. `rfm_scores` – баллы 1–5**

Переводит R, F, M в баллы:

* **R** — квинтили (`NTILE(5)`): 5 \= самый свежий, 1 \= самый давний.  
* **F** — явные пороги: 1 чек → 1, 2 → 2, 3 → 3, 4–216 → 4, 217+ → 5\. Это нужно, потому что почти половина клиентов имеет 1 чек, и квинтили разрезали бы одинаковые значения произвольно.  
* **M** — квинтили (`NTILE(5)`): 5 \= самая большая сумма, 1 \= самая маленькая.

### **4\. `segmented` – сегменты**

На основе комбинации баллов R, F, M присваивает каждому клиенту группу:

* **Ценные** — свежие, частые, с суммой выше средней.  
* **Ценные под риском** — дорогие, но давно не покупали или покупают редко.  
* **Новички** — ровно один чек, недавно.  
* **Перспективные** — свежие, но пока редкие (2–3 чека).  
* **Требуют внимания** — давно не покупали, но были частыми.  
* **Потерянные** — давно, один чек, низкая сумма.  
* **Разовые / средние** — все остальные.

### **5\. Финальный `SELECT`**

Выводит **детальную таблицу по каждому клиенту**: карта, дата последней покупки, recency, frequency, monetary, баллы R/F/M и сегмент.

Дополнительный скрипт для вывода сводки

```sql
WITH params AS (
   SELECT
       (MAX(datetime)::date + INTERVAL '1 day')::date AS analysis_date
   FROM bonuscheques
   WHERE card ~ '^[0-9]{13}$'
),
client_metrics AS (
   SELECT
       b.card,
       MAX(b.datetime)::date                        AS last_purchase,
       p.analysis_date - MAX(b.datetime)::date      AS recency_days,
       COUNT(DISTINCT b.doc_id)                     AS frequency,
       SUM(b.summ_with_disc)                        AS monetary
   FROM bonuscheques b
   CROSS JOIN params p
   WHERE b.card IS NOT NULL
     AND b.card ~ '^[0-9]{13}$'
   GROUP BY b.card, p.analysis_date
),
rfm_scores AS (
   SELECT
       *,
       NTILE(5) OVER (ORDER BY recency_days DESC) AS r,
           CASE
           WHEN frequency = 1 THEN 1
           WHEN frequency = 2 THEN 2
           WHEN frequency = 3 THEN 3
           WHEN frequency BETWEEN 4 AND 216 THEN 4
           ELSE 5
       END AS f,
       NTILE(5) OVER (ORDER BY monetary ASC) AS m
   FROM client_metrics
),
segmented AS (
   SELECT
       *,
       CASE
           WHEN r >= 3 AND f >= 4 AND m >= 3
               THEN 'Ценные'
           WHEN m >= 4 AND (r <= 2 OR f <= 3)
               THEN 'Ценные под риском'
           WHEN f = 1 AND r >= 4
               THEN 'Новички'
           WHEN r >= 4 AND f <= 3 AND m >= 3
               THEN 'Перспективные'
           WHEN r <= 2 AND f >= 3
               THEN 'Требуют внимания'
           WHEN r <= 2 AND f = 1 AND m <= 2
               THEN 'Потерянные'
           ELSE 'Разовые / средние'
       END AS segment
   FROM rfm_scores
)
SELECT * FROM segmented;
WITH params AS (
   SELECT
       (MAX(datetime)::date + INTERVAL '1 day')::date AS analysis_date
   FROM bonuscheques
   WHERE card ~ '^[0-9]{13}$'
),
client_metrics AS (
   SELECT
       b.card,
       MAX(b.datetime)::date                        AS last_purchase,
       p.analysis_date - MAX(b.datetime)::date      AS recency_days,
       COUNT(DISTINCT b.doc_id)                     AS frequency,
       SUM(b.summ_with_disc)                        AS monetary
   FROM bonuscheques b
   CROSS JOIN params p
   WHERE b.card IS NOT NULL
     AND b.card ~ '^[0-9]{13}$'
   GROUP BY b.card, p.analysis_date
),
rfm_scores AS (
   SELECT
       *,
       NTILE(5) OVER (ORDER BY recency_days DESC) AS r,
       CASE
           WHEN frequency = 1 THEN 1
           WHEN frequency = 2 THEN 2
           WHEN frequency = 3 THEN 3
           WHEN frequency BETWEEN 4 AND 216 THEN 4
           ELSE 5
       END AS f,
       NTILE(5) OVER (ORDER BY monetary ASC) AS m
   FROM client_metrics
),
segmented AS (
   SELECT
       *,
       CASE
           WHEN r >= 3 AND f >= 4 AND m >= 3
               THEN 'Ценные'
           WHEN m >= 4 AND (r <= 2 OR f <= 3)
               THEN 'Ценные под риском'
           WHEN f = 1 AND r >= 4
               THEN 'Новички'
           WHEN r >= 4 AND f <= 3 AND m >= 3
               THEN 'Перспективные'
           WHEN r <= 2 AND f >= 3
               THEN 'Требуют внимания'
           WHEN r <= 2 AND f = 1 AND m <= 2
               THEN 'Потерянные'
           ELSE 'Разовые / средние'
       END AS segment
   FROM rfm_scores
)
SELECT
   segment,
   COUNT(*)                                      AS clients,
   ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER (), 1) AS pct_clients,
   ROUND(AVG(recency_days), 1)                   AS avg_recency_days,
   ROUND(AVG(frequency), 2)                      AS avg_frequency,
   ROUND(AVG(monetary), 2)                       AS avg_monetary,
   ROUND(SUM(monetary) / NULLIF(SUM(frequency), 0), 2) AS avg_check,
   SUM(monetary)                                 AS total_monetary,
   ROUND(100.0 * SUM(monetary) / SUM(SUM(monetary)) OVER (), 1) AS pct_revenue
FROM segmented
GROUP BY segment
ORDER BY total_monetary DESC;
```

## **Рекомендации по RFM-сегментам**

### **Рекомендации по каждому сегменту**

**1\. Ценные (1290 клиентов, 21,8%)**

Это самые активные и важные клиенты, которые часто совершают покупки. Также именно они приносят большую часть выручки компании (60,3%). Поэтому важно поддерживать их интерес и не допускать, чтобы они перестали покупать.

**Рекомендации:**

* Предлагать таким клиентам скидки и специальные предложения.  
* Отправлять информацию о новых товарах и акциях.  
* По возможности давать им небольшие бонусы за покупки, чтобы они продолжали возвращаться.  
* Стараться поддерживать с ними постоянную связь.

**2\. Ценные под риском (1182 клиента, 19,9%)**

Раньше эти клиенты достаточно активно покупали, но сейчас прошло уже много времени с момента их последней покупки. При этом они всё ещё приносят компании довольно большую часть выручки (23,7%). Поэтому есть риск их потерять.

**Рекомендации:**

* Попробовать вернуть их с помощью персональных скидок.  
* Отправить сообщение с напоминанием о компании и предложить что-нибудь интересное.  
* Предложить бонус на следующую покупку.  
* Обратить особое внимание на эту группу, так как её потеря может заметно повлиять на выручку.

**3\. Разовые / средние (1474 клиента, 24,9%)**

Это самая большая группа клиентов. Они покупают не очень часто, и средняя сумма их покупок не слишком высокая. Возможно, пока у них нет привычки регулярно возвращаться в компанию.

**Рекомендации:**

* Предлагать скидку на следующую покупку.  
* Использовать массовые рассылки с сезонными предложениями.  
* Напоминать о программе лояльности.

**4\. Потерянные (1006 клиентов, 17%)**

Эти клиенты давно ничего не покупали, а средняя частота покупок у них очень низкая. Возможно, они больше не заинтересованы в предложениях компании. Можно не тратить на них слишком много средств и внимания.

**Рекомендации:**

* Попробовать вернуть их с помощью специальной скидки.  
* Отправить письмо или сообщение с предложением снова воспользоваться услугами компании.  
* Использовать массовые рассылки с сезонными предложениями.

**5\. Новички (641 клиент, 10,8%)**

Это клиенты, которые недавно совершили первую покупку. Пока они ещё не успели сформировать привычку покупать регулярно, поэтому важно заинтересовать их и мотивировать вернуться.

**Рекомендации:**

* Предложить небольшой бонус на следующую покупку с ограниченным сроком действия.  
* Отправить благодарность за первый заказ.  
* Рассказать о других товарах и бонусной системе компании.

**6\. Перспективные (191 клиент, 3,2%)**

Эти клиенты недавно совершали покупки и уже покупали больше одного раза. Пока их не очень много, но они могут стать постоянными клиентами в будущем.

**Рекомендации:**

* Предлагать им интересные акции и скидки.  
* Отправлять информацию о новых товарах.  
* Поощрять повторные покупки с помощью небольших бонусов.

**7\. Требуют внимания (142 клиента, 2,4%)**

Эти клиенты раньше совершали несколько покупок, но достаточно давно не возвращались. Возможно, они постепенно теряют интерес к компании, поэтому стоит попробовать напомнить им о себе.

**Рекомендации:**

* Отправить им персональное предложение или скидку.  
* Напомнить о товарах, которые они покупали раньше.  
* Попробовать выяснить, почему они перестали покупать.  
* Предложить бонус за возвращение.

### **Общий вывод**

По результатам анализа видно, что наибольшую часть выручки приносят ценные клиенты и ценные клиенты под риском. Вместе они составляют 41,7% от общего количества клиентов, но приносят 84% всей выручки. Поэтому компании стоит в первую очередь уделять внимание именно этим группам.

Также важно работать с новичками и перспективными клиентами, чтобы в будущем они стали постоянными покупателями. А для потерянных клиентов можно попробовать провести отдельную акцию по возвращению, чтобы понять, есть ли смысл продолжать с ними работу.

