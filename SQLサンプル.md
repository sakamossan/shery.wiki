### 特定ジャンルに属する商品の一覧を取得する

例えば

- ジャンル`ガム`に属する
- レビューが多いものを優先
- レビュー点数が低いものは出さない

```sql
SELECT 
	item.code, 
	item.price, 
	item.review_count, 
	item.review_average, 
	item.name 
FROM rakuten_item item
  JOIN rakuten_item_genres i_g ON item.code = i_g.item_id
  JOIN rakuten_genre genre     ON genre.id = i_g.genre_id
WHERE
  genre.name = 'ガム' AND
  item.review_average > 3
ORDER BY item.review_count DESC
;
```

### ジャンルごとの商品点数

```sql
SELECT
    genre.name,
    COUNT(genre.name)
FROM rakuten_genre genre
  JOIN rakuten_item_genres i_g ON genre.id  = i_g.genre_id
  JOIN rakuten_item item       ON item.code = i_g.item_id
WHERE genre.name IN (
    'ウェットフード',
    'ドライフード',
    'ガム',
    'おやつ',
    'サプリ',
    '水',
    'ミルク',
    '離乳食',
    'その他'
)
GROUP BY genre.name
;
```
