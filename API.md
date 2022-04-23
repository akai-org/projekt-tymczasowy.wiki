Do podglądu: https://jsonformatter.org/

### Lista zbiórek: GET /api/v1/fundraisers

##### Przykładowa odpowiedź
```json
{"success":true,"fundraisers":[{"fundraiser_id":1,"active":1,"creator_id":3,"created_on":"2022-04-23 10:04:09","name":"Zbiórka dla uchodźców","description":"Opis zbiórki","photo_url":null,"latitude":null,"longitude":null,"city":"Poznań","street":"Murawa 12/18b","postcode":"61-655","finish_date":"2022-08-24","current_quantity":14,"required_quantity":610,"requirements":[{"fundraiser_id":1,"product_id":5,"required_quantity":null,"current_quantity":0,"priority":2,"product_name":"Apteczki","category_name":"Artykuły medyczne","category_id":1},{"fundraiser_id":1,"product_id":7,"required_quantity":10,"current_quantity":2,"priority":1,"product_name":"Kurtki, płaszcze","category_name":"Ubrania","category_id":2},{"fundraiser_id":1,"product_id":10,"required_quantity":500,"current_quantity":8,"priority":3,"product_name":"Konserwy","category_name":"Jedzenie","category_id":3},{"fundraiser_id":1,"product_id":11,"required_quantity":100,"current_quantity":4,"priority":2,"product_name":"Kasza, ryż, makaron","category_name":"Jedzenie","category_id":3}],"categories":[{"category_name":"Artykuły medyczne","priority":2,"category_id":1},{"category_name":"Ubrania","priority":1,"category_id":2},{"category_name":"Jedzenie","priority":3,"category_id":3}]}]}
```