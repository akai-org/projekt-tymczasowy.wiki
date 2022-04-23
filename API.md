Do podglądu: https://jsonformatter.org/

Autoryzacja przez Authorization: Bearer \<klucz\> luuuuub **zostawić puste** to zaloguje użytkownika o ID 1 i username "michal"

## Logowanie
#### POST /api/v1/login
Login: "zapps", haslo: "admin"
#### Ciało zapytania
```json
{"username": "login", "password": "haslo"}
```
##### Przykładowa odpowiedź
```json
{"token": "<token>"}
```

```js
fetch(url, {
  method: 'POST',
  headers: {
    'Accept': 'application/json, text/plain, */*',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({username: 'zapps', password: 'admin'})
}).then(res => res.json())
  .then(res => console.log(res));
```


## Lista zbiórek
#### GET /api/v1/fundraisers
##### Przykładowa odpowiedź
```json
{"success":true,"fundraisers":[{"fundraiser_id":1,"active":1,"creator_id":3,"created_on":"2022-04-23 10:04:09","name":"Zbiórka dla uchodźców","description":"Opis zbiórki","photo_url":null,"latitude":null,"longitude":null,"city":"Poznań","street":"Murawa 12/18b","postcode":"61-655","finish_date":"2022-08-24","current_quantity":14,"required_quantity":610,"requirements":[{"fundraiser_id":1,"product_id":5,"required_quantity":null,"current_quantity":0,"priority":2,"product_name":"Apteczki","category_name":"Artykuły medyczne","category_id":1},{"fundraiser_id":1,"product_id":7,"required_quantity":10,"current_quantity":2,"priority":1,"product_name":"Kurtki, płaszcze","category_name":"Ubrania","category_id":2},{"fundraiser_id":1,"product_id":10,"required_quantity":500,"current_quantity":8,"priority":3,"product_name":"Konserwy","category_name":"Jedzenie","category_id":3},{"fundraiser_id":1,"product_id":11,"required_quantity":100,"current_quantity":4,"priority":2,"product_name":"Kasza, ryż, makaron","category_name":"Jedzenie","category_id":3}],"categories":[{"category_name":"Artykuły medyczne","priority":2,"category_id":1,"required_quantity":null,"current_quantity":0},{"category_name":"Ubrania","priority":1,"category_id":2,"required_quantity":10,"current_quantity":2},{"category_name":"Jedzenie","priority":3,"category_id":3,"required_quantity":500,"current_quantity":12}]}]}
```

## Lista produktów i kategorii
#### GET /api/v1/products
##### Przykładowa odpowiedź
```json
{"success":true,"products":[{"category_id":1,"name":"Artykuły medyczne","products":[{"product_id":4,"name":"Leki","carbon_footprint":null},{"product_id":5,"name":"Apteczki","carbon_footprint":null},{"product_id":6,"name":"Pierwsza pomoc","carbon_footprint":null}]},{"category_id":2,"name":"Ubrania","products":[{"product_id":7,"name":"Kurtki, płaszcze","carbon_footprint":100},{"product_id":8,"name":"Bluzki, bluzy","carbon_footprint":70},{"product_id":9,"name":"Buty","carbon_footprint":60}]},{"category_id":3,"name":"Jedzenie","products":[{"product_id":10,"name":"Konserwy","carbon_footprint":10},{"product_id":11,"name":"Kasza, ryż, makaron","carbon_footprint":5}]}]}
```

## Lista nagród
#### GET /api/v1/rewards
##### Przykładowa odpowiedź
```json
{"success":true,"rewards":[{"reward_id":1,"name":"Bilet 1-dniowy MPK Poznań","description":"Dostaniesz na pocztę bilet 1-dniowy, aktywny od momentu wykorzystania nagrody.","active":1,"created_on":"2022-04-23 10:57:40","points_cost":200,"one_per_user":0}]}
```

## Strona profilu
Wszystko potrzebne do dashboardu włącznie z listą dostępnych bonów
#### GET /api/v1/users/:id
##### Przykładowa odpowiedź
```json
{"success":true,"user":{"user_id":1,"name":"Maciej Kaszkowiak","registered_on":"2022-04-23 10:05:21","account_type":1,"description":null,"profile_photo":null,"website_url":"https://kaszkowiak.org","points":100,"declarations":[{"user_id":1,"fundraiser_id":1,"product_id":8,"quantity_missing":1,"deadline":"2022-05-01","product_name":"Bluzki, bluzy","category_name":"Ubrania","category_id":2,"name":"Zbiórka dla uchodźców","city":"Poznań","street":"Murawa 12/18b","postcode":"61-655","finish_date":"2022-08-24","latitude":null,"longitude":null}],"redeems":[{"redeem_id":1,"user_id":1,"reward_id":1,"redeemed_on":"2022-04-23 10:58:38","points_used":200,"name":"Bilet 1-dniowy MPK Poznań","description":"Dostaniesz na pocztę bilet 1-dniowy, aktywny od momentu wykorzystania nagrody.","one_per_user":0}],"subscriptions":[{"user_id":1,"fundraiser_id":1,"active":1,"creator_id":3,"created_on":"2022-04-23 10:04:09","name":"Zbiórka dla uchodźców","description":"Opis zbiórki","photo_url":null,"latitude":null,"longitude":null,"city":"Poznań","street":"Murawa 12/18b","postcode":"61-655","finish_date":"2022-08-24"}],"donation_history":[{"donation_id":1,"user_id":1,"fundraiser_id":1,"date":"2022-04-23 10:54:58","points_reward":300,"active":1,"creator_id":3,"created_on":"2022-04-23 10:04:09","name":"Zbiórka dla uchodźców","description":"Opis zbiórki","photo_url":null,"latitude":null,"longitude":null,"city":"Poznań","street":"Murawa 12/18b","postcode":"61-655","finish_date":"2022-08-24","products":[{"donation_id":1,"product_id":7,"quantity":2,"product_name":"Kurtki, płaszcze","category_name":"Ubrania","category_id":2},{"donation_id":1,"product_id":10,"quantity":8,"product_name":"Konserwy","category_name":"Jedzenie","category_id":3},{"donation_id":1,"product_id":11,"quantity":4,"product_name":"Kasza, ryż, makaron","category_name":"Jedzenie","category_id":3}]}]},"rewards":[{"reward_id":1,"name":"Bilet 1-dniowy MPK Poznań","description":"Dostaniesz na pocztę bilet 1-dniowy, aktywny od momentu wykorzystania nagrody.","active":1,"created_on":"2022-04-23 10:57:40","points_cost":200,"one_per_user":0}]}
```
## Subskrybowanie zbiórki
#### POST /api/v1/fundraisers/[ID zbiorki]/subscribe

##### Przykładowa odpowiedź
```js
{"success":true}
```

## Odsubskrybowanie zbiórki
#### POST /api/v1/fundraisers/[ID zbiorki]/unsubscribe

##### Przykładowa odpowiedź
```js
{"success":true}
```


## Odbieranie nagród
#### POST /api/v1/rewards/[ID nagrody]/redeem

##### Przykładowa odpowiedź
```js
{"success":true}
```

lub wyrzuci 418 jak nie masz punktow

lub 400 jak cos innego nie tak