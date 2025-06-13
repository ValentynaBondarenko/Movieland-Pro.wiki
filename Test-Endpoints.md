`http://localhost:8080/api/v1/movies?sortBy=yearOfRelease&order=asc&page=1&size=10`
`curl -X GET "http://localhost:8080/api/v1/movies?sortBy=yearOfRelease&order=asc&page=1&size=10" \
     -H "Accept: application/json"`

`curl -X GET http://localhost:8080/api/v1/movies -H "Accept: application/json"`

`curl -X POST http://localhost:8080/api/v1/movies \
  -H "Content-Type: application/json" \
  -u admin:admin123 \
  -d '{
    "nameUkrainian": "Мої думки тихі",
    "nameNative": "My Thoughts Are Silent",
    "yearOfRelease": 2019,
    "description": "Українська комедійна драма про звукорежисера, який їде до Карпат записувати звуки для гри.",
    "price": 150.0,
    "rating": 8.2,
    "picturePath": "/images/my_thoughts_are_silent.jpg",
    "countries": [
      {
        "id": 1,
        "name": "Ukraine"
      }
    ],
    "genres": [
      {
        "id": 2,
        "name": "Drama"
      },
      {
        "id": 5,
        "name": "Comedy"
      }
    ]
  }'
`

`curl -X PUT http://localhost:8080/api/v1/movies/1 \
  -H "Content-Type: application/json" \
  -u admin:admin123 \
  -d '{
    "nameUkrainian": "Мої думки тихі (оновлено)",
    "nameNative": "My Thoughts Are Silent (Updated)",
    "yearOfRelease": 2019,
    "description": "Оновлений опис української комедійної драми.",
    "price": 160.0,
    "rating": 8.3,
    "picturePath": "/images/my_thoughts_are_silent_updated.jpg",
    "countries": [
      {
        "id": 1,
        "name": "Ukraine"
      }
    ],
    "genres": [
      {
        "id": 2,
        "name": "Drama"
      },
      {
        "id": 5,
        "name": "Comedy"
      }
    ]
  }'
`

`curl -X GET "http://localhost:8080/api/v1/movies?sortBy=rating&order=desc" \
     -H "Accept: application/json"
`