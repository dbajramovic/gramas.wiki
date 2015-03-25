_Diskutovati o razdvajanju tabela User i Admin u potpunosti (bez foreign keya)
  Ukoliko servis zahtjeva super-administratorske privilegije, servis može uslužiti samo super-administratora. 
  Ukoliko servis zahtjeva administratorske privilegije, servis može uslužiti administratore i super-administratora. 
  Ukoliko servis zahtjeva da je korisnik prijavljen na sistem, servis može uslužiti administratore i korisnike tipa User._

Rest servisi

# 1. Admin_Kontroler

## 1.1. get Admin
    - vraća korisnika tipa administrator
    - zahtjeva administratorske privilegije 
    - putanja: /admins/[user_id]
    - parametar: user_id
    - tip metode: GET
    - vraća JSON

## 1.2. get all Admins
    - vraća sve korisnika tipa administrator
    - zahtjeva super-administratorske privilegije 
    - putanja: /admins
    - tip metode: GET
    - tip odgovora: JSON

## 1.3. create Admin
    - kreira korisnika s administratorskim privilegijama
    - zahtjeva super-administratorske privilegije
    - putanja: /admins
    - parametar: podaci za administratora(JSON)
    - tip metode: PUT
    - tip odgovora: JSON

## 1.4. delete Admin
    - briše korisnika tipa administrator
    - zahtjeva super-administratorske privilegije 
    - putanja: /admins/delete/[user_id]
    - parametar: user_id - id korisnika koji se briše
    - tip metode: DELETE
    - tip odgovora: JSON

## 1.5 update Admin
    - ažurira podatke korisnika tipa administrator
    - zahtjeva administratorske privilegije 
    - putanja: /admins/[admin_id]
    - parametar: podaci za administratora(JSON)
    - tip metode: POST
    - tip odgovora: JSON

# 2. User_Kontroler

## 2.1. get User
    - vraća određenog korisnika tipa User
    - zahtjeva da je korisnik prijavljen na sistem
    - putanja: /users/[user_id]
    - parametar: user_id
    - tip metode: GET
    - vraća: JSON

## 2.2. get all Users
    - vraća sve korisnike tipa User
    - zahtjeva da je korisnik prijavljen na sistem 
    - putanja: /users
    - tip metode: GET
    - tip odgovora: JSON

## 2.3. create User
    - kreira korisnika tipa User
    - zahtjeva administratorske privilegije
    - putanja: /users
    - parametar: podaci za administratora(JSON)
    - tip metode: PUT
    - tip odgovora: JSON

## 2.4. delete User
    - briše određenog korisnika tipa User
    - zahtjeva administratorske privilegije 
    - putanja: /users/[user_id]
    - parametar: user_id - id korisnika koji se briše
    - tip metode: DELETE
    - tip odgovora: JSON

## 2.5 update User
    - ažurira podatke korisnika tipa administrator
    - zahtjeva administratorske privilegije 
    - putanja: /users/[user_id]
    - parametar: podaci za korisnika tipa User(JSON)
    - tip metode: POST
    - tip odgovora: JSON

# 3. Article_Kontroler

## 3.1. get Article
    - vraća određeni model Article u JSON obliku
    - zahtjeva da je korisnik prijavljen na sistem
    - putanja: /articles/[article_id]
    - parametar: article_id
    - tip metode: GET
    - vraća JSON

## 3.2. get all Articles
    - vraća sve modele Article(listu)
    - zahtjeva da je korisnik prijavljen na sistem 
    - putanja: /articles
    - parametar:
    - tip metode: GET
    - tip odgovora: JSON

## 3.3. create new Article
    - kreira novi model Article
    - zahtjeva administratorske privilegije
    - putanja: /articles
    - parametar: podaci za artikal(JSON)
    - tip metode: PUT
    - tip odgovora: JSON

## 3.4. delete Article
    - briše određeni model Article
    - zahtjeva administratorske privilegije 
    - putanja: /articles/[article_id]
    - parametar: article_id - id artikla koji se briše
    - tip metode: DELETE
    - tip odgovora: JSON

## 3.5 update Article
    - ažurira podatke modela Article
    - zahtjeva da korisnik  bude prijavljen na sistem 
    - putanja: /articles/[article_id]
    - parametar: podaci za artikal(JSON)
    - tip metode: POST
    - tip odgovora: JSON

# 4. Question_Kontroler

## 4.1. get Question
    - vraća određeni model Question u JSON obliku
    - zahtjeva da je korisnik prijavljen na sistem
    - putanja: /questions/[question_id]
    - parametar: question_id
    - tip metode: GET
    - vraća JSON

## 4.2. get all Articles
    - vraća sve modele Questions
    - zahtjeva da je korisnik prijavljen na sistem 
    - putanja: /questions
    - tip metode: GET
    - tip odgovora: JSON

## 4.3. create new Question
    - kreira novi model Question
    - zahtjeva da korisnik bude prijavljen na sistem
    - putanja: /questions
    - parametar: parametri za model Question(JSON)
    - tip metode: PUT
    - tip odgovora: JSON

## 4.4. delete Question
    - briše model Question
    - zahtjeva da korisnik bude prijavljen na sistem 
    - putanja: /questions/[question_id]
    - parametar: question_id - id pitanja koje se briše
    - tip metode: DELETE
    - tip odgovora: JSON

## 4.5 update Question
    - ažurira podatke za model Question
    - zahtjeva da korisnik bude prijavljen na sistem 
    - putanja: /questions/[question_id]
    - parametar: parametri modela Question(JSON)
    - tip metode: POST
    - tip odgovora: JSON

# 5. Artisan_Kontroler

## 5.1. get Artisan
    - vraća određeni model Artisan u JSON obliku
    - zahtjeva da je korisnik prijavljen na sistem
    - putanja: /artisans/[artisan_id]
    - parametar: artisan_id
    - tip metode: GET
    - vraća JSON

## 5.2. get all Articles
    - vraća sve modele tipa Article
    - zahtjeva da je korisnik prijavljen na sistem 
    - putanja: /artisans
    - tip metode: GET
    - tip odgovora: JSON

## 5.3. create new Article
    - kreira model Artisan
    - zahtjeva da korisnik bude prijavljen na sistem
    - putanja: /artisans
    - parametar: parametri za model Artisan(JSON)
    - tip metode: PUT
    - tip odgovora: JSON

## 5.4. delete Artisan
    - briše model Artisan
    - zahtjeva da korisnik bude prijavljen na sistem 
    - putanja: /artisans/[artisan_id]
    - parametar: artisan_id - artisan_id objekta koji se briše
    - tip metode: DELETE
    - tip odgovora: JSON

## 5.5 update Artisan
    - ažurira podatke za model Artisan
    - zahtjeva da korisnik bude prijavljen na sistem 
    - putanja: /artisans/[artisan_id]
    - parametar: parametri modela Artisan(JSON)
    - tip metode: PUT
    - tip odgovora: JSON

# 6. Discount_Kontroler

## 6.1. get Discount
    - vraća određeni model Discount u JSON obliku
    - zahtjeva da je korisnik prijavljen na sistem
    - putanja: /discounts/[discount_id]
    - parametar: discount_id
    - tip metode: GET
    - vraća JSON

## 6.2. get all Discounts
    - vraća sve modele tipa Discount
    - zahtjeva da je korisnik prijavljen na sistem 
    - putanja: /discounts
    - tip metode: GET
    - tip odgovora: JSON

## 6.3. create new Discount
    - kreira model Discount
    - zahtjeva da korisnik bude prijavljen na sistem
    - putanja: /discounts
    - parametar: parametri za model Discount(JSON)
    - tip metode: PUT
    - tip odgovora: JSON

## 6.4. delete Discount
    - briše model Discount
    - zahtjeva da korisnik bude prijavljen na sistem 
    - putanja: /discounts/[discount_id]
    - parametar: discount_id - discount_id objekta koji se briše
    - tip metode: DELETE
    - tip odgovora: JSON

## 6.5 update Discount
    - ažurira podatke za model Discount
    - zahtjeva da korisnik bude prijavljen na sistem 
    - putanja: /discounts/[discount_id]
    - parametar: parametri modela Discount(JSON)
    - tip metode: POST
    - tip odgovora: JSON

# 7. QuestionResponse_Kontroler

## 7.1. get QuestionResponse
    - vraća model QuestionResponse u JSON obliku
    - zahtjeva da je korisnik prijavljen na sistem
    - putanja: /questionResponses/[qresponse_id]
    - parametar: qresponse_id
    - tip metode: GET
    - vraća JSON

## 7.2. get all QuestionResponses
    - vraća sve modele tipa QuestionResponse
    - zahtjeva da je korisnik prijavljen na sistem 
    - putanja: /questionResponses
    - tip metode: GET
    - tip odgovora: JSON

## 7.3. create new QuestionResponse
    - kreira model QuestionResponse
    - zahtjeva da korisnik bude prijavljen na sistem
    - putanja: /questionResponses
    - parametar: parametri za model QuestionResponse(JSON)
    - tip metode: PUT
    - tip odgovora: JSON

## 7.4. delete QuestionResponse
    - briše model QuestionResponse
    - zahtjeva da korisnik bude prijavljen na sistem 
    - putanja: /questionResponses/[qresponse_id]
    - parametar: qresponse_id - qresponse_id objekta koji se briše
    - tip metode: DELETE
    - tip odgovora: JSON

## 7.5 update QuestionResponse
    - ažurira podatke za model QuestionResponse
    - zahtjeva da korisnik bude prijavljen na sistem 
    - putanja: /questionResponses/[qresponse_id]
    - parametar: parametri modela QuestionResponse(JSON)
    - tip metode: POST
    - tip odgovora: JSON

# 8. ArticleType_Kontroler

## 8.1. get ArticleType
    - vraća određeni model ArticleType u JSON obliku
    - zahtjeva da je korisnik prijavljen na sistem
    - putanja: /articleTypes/[articletype_id]
    - parametar: articletype_id
    - tip metode: GET
    - vraća JSON

## 8.2. get all ArticleTypes
    - vraća sve modele tipa ArticleType
    - zahtjeva da je korisnik prijavljen na sistem 
    - putanja: /articleTypes
    - tip metode: GET
    - tip odgovora: JSON

## 8.3. create new ArticleType
    - kreira model ArticleType
    - zahtjeva da korisnik bude prijavljen na sistem
    - putanja: /articleTypes
    - parametar: parametri za model ArticleType
    - tip metode: PUT
    - tip odgovora: JSON

## 8.4. delete ArticleType
    - briše model ArticleType
    - zahtjeva da korisnik bude prijavljen na sistem 
    - putanja: /articleTypes/[articletype_id]
    - parametar: articletype_id - articletype_id objekta koji se briše
    - tip metode: DELETE
    - tip odgovora: JSON

## 8.5 update ArticleType
    - ažurira podatke za model ArticleType
    - zahtjeva da korisnik bude prijavljen na sistem 
    - putanja: /articleTypes/[articletype_id]
    - parametar: parametri modela ArticleType
    - tip metode: POST
    - tip odgovora: JSON

# 9. Request_Kontroler

## 9.1. get Request
    - vraća model Request u JSON obliku
    - zahtjeva da je korisnik prijavljen na sistem
    - putanja: /requests/[request_id]
    - parametar: request_id
    - tip metode: GET
    - vraća JSON

## 9.2. get all Requests
    - vraća sve modele tipa Request
    - zahtjeva da je korisnik prijavljen na sistem 
    - putanja: /requests
    - tip metode: GET
    - tip odgovora: JSON

## 9.3. create new Request
    - kreira model Request
    - zahtjeva da korisnik bude prijavljen na sistem
    - putanja: /requests
    - parametar: parametri za model Request(JSON)
    - tip metode: PUT
    - tip odgovora: JSON

## 9.4. delete Request
    - briše model Request
    - zahtjeva da korisnik bude prijavljen na sistem 
    - putanja: /requests/[request_id]
    - parametar: request_id - request_id objekta koji se briše
    - tip metode: DELETE
    - tip odgovora: JSON

## 9.5 update Request
    - ažurira podatke za model Request
    - zahtjeva da korisnik bude prijavljen na sistem 
    - putanja: /requests/[request_id]
    - parametar: parametri modela Request(JSON)
    - tip metode: POST
    - tip odgovora: JSON

# 10. RequestResponse_Kontroler

## 10.1. get RequestResponse
    - vraća model RequestResponse u JSON obliku
    - zahtjeva da je korisnik prijavljen na sistem
    - putanja: /requestResponses/[requestresponse_id]
    - parametar: requestresponse_id
    - tip metode: GET
    - vraća JSON

## 10.2. get all RequestResponses
    - vraća sve modele tipa RequestResponse
    - zahtjeva da je korisnik prijavljen na sistem 
    - putanja: /requestResponses
    - tip metode: GET
    - tip odgovora: JSON

## 10.3. create new RequestResponse
    - kreira model RequestResponse
    - zahtjeva da korisnik bude prijavljen na sistem
    - putanja: /requestResponses
    - parametar: parametri za model RequestResponse(JSON)
    - tip metode: PUT
    - tip odgovora: JSON

## 10.4. delete RequestResponse
    - briše model RequestResponse
    - zahtjeva da korisnik bude prijavljen na sistem 
    - putanja: /requestResponses/[requestresponse_id]
    - parametar: requestresponse_id - requestresponse_id objekta koji se briše
    - tip metode: DELETE
    - tip odgovora: JSON

## 10.5 update RequestResponse
    - ažurira podatke za model RequestResponse
    - zahtjeva da korisnik bude prijavljen na sistem 
    - putanja: /requestResponses/[requestresponse_id]
    - parametar: parametri modela Request(JSON)
    - tip metode: POST
    - tip odgovora: JSON

# 11. RequestOfArticle_Kontroler

## 11.1. get RequestofArticle
    - vraća model RequestOfArticle u JSON obliku
    - zahtjeva da je korisnik prijavljen na sistem
    - putanja: /requestOfArticle/[requestOfArticle_id]
    - parametar: requestOfArticle_id
    - tip metode: GET
    - vraća JSON

## 11.2. get all RequestOfArticles
    - vraća sve modele tipa RequestOfArticle
    - zahtjeva da je korisnik prijavljen na sistem 
    - putanja: /requestOfArticles
    - tip metode: GET
    - tip odgovora: JSON

## 11.3. create new RequestOfArticle
    - kreira model RequestOfArticle
    - zahtjeva da korisnik bude prijavljen na sistem
    - putanja: /requestOfArticle
    - parametar: parametri za model RequestOfArticle(JSON)
    - tip metode: PUT
    - tip odgovora: JSON

## 11.4. delete RequestOfArticle
    - briše model RequestOfArticle
    - zahtjeva da korisnik bude prijavljen na sistem 
    - putanja: /requestOfArticles/[requestOfArticle_id]
    - parametar: requestOfArticle_id - requestOfArticle_id objekta koji se briše
    - tip metode: DELETE
    - tip odgovora: JSON

## 11.5 update RequestOfArticle
    - ažurira podatke za model RequestOfArticle
    - zahtjeva da korisnik bude prijavljen na sistem 
    - putanja: /requestOfArticles/[requestOfArticle_id]
    - parametar: parametri modela RequestOfArticle(JSON)
    - tip metode: POST
    - tip odgovora: JSON

# 12. SuperAdmin_Kontroler

## 12.1. get SuperAdmin
    - vraća korisnika tipa administrator
    - zahtjeva Super-administratorske privilegije 
    - putanja: /superAdmins/[superadmin_id]
    - parametar: superadmin_id
    - tip metode: GET
    - vraća JSON

# 13. Utilities_Kontroler

## 13.1. ...uskoro...