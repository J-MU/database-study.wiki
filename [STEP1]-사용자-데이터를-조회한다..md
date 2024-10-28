 - 최근 1년 동안 월별 새로운 사용자 유입 수를 계산하고 이를 내림차순으로 정렬한다.
```
    SELECT
        DATE_FORMAT(created_at,"%Y-%m") as incoming_date,
        COUNT(*) as incoming_user_count
    FROM users
    WHERE created_at>=DATE_SUB(NOW(), INTERVAL 1 YEAR)
    GROUP BY YEAR(created_at),MONTH(created_at)
    ORDER BY incoming_user_count DESC;
```
 - 월별 남성과 여성의 수를 구분해 표시한다.
```
    SELECT
       	DATE_FORMAT(created_at,"%Y-%m") as incoming_date,
        gender,
        COUNT(*) as incoming_user_count
    FROM users
    WHERE created_at>=DATE_SUB(NOW(), INTERVAL 1 YEAR)
    GROUP BY YEAR(created_at),MONTH(created_at), gender
    ORDER BY incoming_user_count DESC;
```
 - 활성 사용자를 조회한다. 활성 사용자란 최근 1년 동안 1번 이상 구매 이력이 있는 사용자를 의미한다.
```
    SELECT users.*
        FROM users
        JOIN orders o on users.id = o.user_id AND o.created_at >=DATE_SUB(NOW(), INTERVAL 1 YEAR)
    GROUP BY users.id;
```
 - 한국에서 연도별 활성 사용자 비율을 조회한다.
```
```
 - 최근 1년 동안 10만 원 이상의 구매 이력이 있는 사용자를 조회한다.
```
    SELECT users.*
    FROM users
    JOIN orders o on users.id = o.user_id AND o.created_at >=DATE_SUB(NOW(), INTERVAL 1 YEAR)
    GROUP BY users.id
    HAVING SUM(o.total_amount)>=:threshold;
```
 - 최근 3개월간 구매 이력이 있는 사용자 중, 가입 날짜가 오래된 순서대로 10명 조회한다.
```
    SELECT
        DISTINCT users.id,
        users.country_id,
        users.name,
        users.nickname,
        users.gender,
        users.created_at,
        users.last_modified_at,
        users.deleted
    FROM users
    JOIN orders o on users.id = o.user_id AND o.created_at >=DATE_SUB(NOW(), INTERVAL 3 MONTH)
    ORDER BY users.id
    LIMIT 10;
```
 - 같은 상품을 두 번 이상 구매한 사용자를 조회한다. 단, 상품을 구매한 날짜는 달라야 한다.
```
    SELECT
        o.user_id,
        COUNT(*) AS order_count,
        DATE(o.created_at)
    FROM USERS u
    JOIN ORDERS o ON o.user_id = u.id
    JOIN ORDER_ITEMS oi ON o.id = oi.order_id
    GROUP BY o.user_id, oi.product_id, DATE(o.created_at)
    HAVING order_count >= 2;
```
 - 연도별 VIP 사용자의 수를 조회한다. VIP는 전년도에 1,000만 원 이상 구매한 사용자를 말한다.
```
    SELECT
        COUNT(user_id) as vip_count,
        purchase_statistics.purchase_year-1 as year
    FROM (
        SELECT
            user_id,
            SUM(total_amount)  as total_amount_in_year,
            YEAR(o.created_at) as purchase_year
        FROM orders o
        GROUP BY purchase_year, o.user_id
        HAVING total_amount_in_year >= 10000000
    ) purchase_statistics
    GROUP BY purchase_statistics.purchase_year;
```