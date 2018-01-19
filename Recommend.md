## https://sde-recommendation-ws.herokuapp.com

  `GET` `[userId, type, city]` Returns 5 recommended items according to the rules.

Success Response:

Code: `200 `
Content: 
```json
[ 
 {
  "id" : "107",
  "values" : {
    "itemId" : "107",
    "address" : null,
    "city" : "Toscana",
    "name" : "Normodotati - Iscrizione di squadra € 15",
    "rating" : null,
    "topic" : "Cycling",
    "from" : "2019-07-06T22:00:00Z",
    "to" : "2019-07-07T21:59:59Z",
    "type" : "activity"
  }
 }, {
  "id" : "102",
  "values" : {
    "itemId" : "102",
    "address" : null,
    "city" : "Toscana",
    "name" : "Diversamente Abili - Iscrizione individuale € 0",
    "rating" : null,
    "topic" : "Cycling",
    "from" : "2019-07-06T22:00:00Z",
    "to" : "2019-07-07T21:59:59Z",
    "type" : "activity"
  }
 }, {
  "id" : "106",
  "values" : {
    "itemId" : "106",
    "address" : null,
    "city" : "Toscana",
    "name" : "Normodotati - Iscrizione di squadra promozionale € 10",
    "rating" : null,
    "topic" : "Cycling",
    "from" : "2019-07-06T22:00:00Z",
    "to" : "2019-07-07T21:59:59Z",
    "type" : "activity"
  }
 }, {
  "id" : "101",
  "values" : {
    "itemId" : "101",
    "address" : null,
    "city" : "Toscana",
    "name" : "Normodotati - Individuale promozionale € 10",
    "rating" : null,
    "topic" : "Cycling",
    "from" : "2019-07-06T22:00:00Z",
    "to" : "2019-07-07T21:59:59Z",
    "type" : "activity"
  }
 }, {
  "id" : "109",
  "values" : {
    "itemId" : "109",
    "address" : null,
    "city" : "Toscana",
    "name" : "Granfondo delle Pievi",
    "rating" : null,
    "topic" : "Cycling",
    "from" : "2019-07-06T22:00:00Z",
    "to" : "2019-07-07T21:59:59Z",
    "type" : "activity"
  }
 } 
]
```