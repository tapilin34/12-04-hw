# 1. Одним запросом получите информацию о магазине, в котором обслуживается более 300 покупателей, и выведите в результат следующую информацию:
фамилия и имя сотрудника из этого магазина;
город нахождения магазина;
количество пользователей, закреплённых в этом магазине.

SELECT 
    full_name_personal, 
    city, 
    COUNT(b.id) AS buyers_count
FROM shops AS sh
JOIN buyers AS b ON sh.id = b.shop_id  -- Исправлено условие связи
GROUP BY 
    full_name_personal, 
    city
    HAVING COUNT(b.id) > 300;

# 2. Получите количество фильмов, продолжительность которых больше средней продолжительности всех фильмов.

SELECT COUNT(id) AS films_count
FROM films
WHERE timeless > (
    SELECT AVG(timeless) 
    FROM films
);

# 3. Получите информацию, за какой месяц была получена наибольшая сумма платежей, и добавьте информацию по количеству аренд за этот месяц.

SELECT 
    month, 
    SUM(payment) AS total_sum, 
    COUNT(id) AS rental_count
FROM payment
GROUP BY month
ORDER BY total_sum DESC
LIMIT 1; 

# 4. Посчитайте количество продаж, выполненных каждым продавцом. Добавьте вычисляемую колонку «Премия». Если количество продаж превышает 8000, то значение в колонке будет «Да», иначе должно быть значение «Нет».

SELECT 
    sl.m_id, 
    COUNT(*) AS cnt_sells, 
    IF (COUNT(*) > 8000, 'Да', 'Нет') AS премия
FROM sells AS sl
GROUP BY sl.m_id;

# 5. Фильмы которые никогда не брали в аренду

SELECT f.film_name
FROM films AS f
LEFT JOIN rentals AS r ON f.id = r.film_id 
WHERE r.id IS NULL;
