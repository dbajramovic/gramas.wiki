/*Diskutovati o razdvajanju tabela User i Admin u potpunosti (bez foreign keya)
  Ukoliko servis zahtjeva super-administratorske privilegije, servis može uslužiti samo super-administratora. 
  Ukoliko servis zahtjeva administratorske privilegije, servis može uslužiti administratore i super-administratora. 
  Ukoliko servis zahtjeva da je korisnik prijavljen na sistem, servis može uslužiti administratore i korisnike tipa User. */

Rest servisi

# 1. Admin_Kontroler

## 1.1. getAdmin
    - vraća korisnika tipa administrator
    - zahtijeva administratorske privilegije 
    - putanja: /administrators/getAdmin/[user_id]
    - parametar: user_id
    - tip metode: GET
    - vraća JSON

## 1.2. getAdmins
    - vraća sve korisnika tipa administrator
    - zahtijeva super-administratorske privilegije 
    - putanja: /administrators/getAdmins
    - tip metode: GET
    - tip odgovora: JSON

## 1.3. createAdmin
    - kreira korisnika s administratorskim privilegijama
    - zahtijeva super-administratorske privilegije
    - putanja: /administrators/newAdmin
    - parametar: podaci za administratora
    - tip metode: POST
    - tip odgovora: JSON

## 1.4. deleteAdmin
    - briše korisnika tipa administrator
    - zahtijeva super-administratorske privilegije 
    - putanja: /administrators/deleteAdmin/[user_id]
    - parametar: user_id - id korisnika koji se briše
    - tip metode: DELETE
    - tip odgovora: JSON

## 1.5 updateAdmin
    - ažurira podatke korisnika tipa administrator
    - zahtijeva administratorske privilegije 
    - putanja: /administrators/updateAdmin/[user_id]
    - parametar: podaci za administratora
    - tip metode: PUT
    - tip odgovora: JSON

# 2. User_Kontroler

## 2.1. getuser
    - vraća korisnika tipa User
    - zahtijeva da je korisnik prijavljen na sistem
    - putanja: /users/getUser/[user_id]
    - parametar: user_id
    - tip metode: GET
    - vraća JSON

## 2.2. getUsers
    - vraća sve korisnike tipa User
    - zahtijeva da je korisnik prijavljen na sistem 
    - putanja: /users/getUsers
    - tip metode: GET
    - tip odgovora: JSON

## 2.3. createUser
    - kreira korisnika tipa User
    - zahtijeva administratorske privilegije
    - putanja: /users/newUser
    - parametar: podaci za administratora
    - tip metode: POST
    - tip odgovora: JSON

## 2.4. deleteUser
    - briše korisnika tipa User
    - zahtijeva administratorske privilegije 
    - putanja: /users/deleteUser/[user_id]
    - parametar: user_id - id korisnika koji se briše
    - tip metode: DELETE
    - tip odgovora: JSON

## 2.5 updateUser
    - ažurira podatke korisnika tipa administrator
    - zahtijeva administratorske privilegije 
    - putanja: /users/updateUser/[user_id]
    - parametar: podaci za korisnika tipa User
    - tip metode: PUT
    - tip odgovora: JSON

# 3. Article_Kontroler

## 3.1. getArticle
    - vraća model Article u JSON obliku
    - zahtijeva da je korisnik prijavljen na sistem
    - putanja: /articles/getArticle/[article_id]
    - parametar: user_id
    - tip metode: GET
    - vraća JSON

## 3.2. getArticles
    - vraća sve modele Article
    - zahtijeva da je korisnik prijavljen na sistem 
    - putanja: /articles/getArticles
    - parametar: user_id
    - tip metode: GET
    - tip odgovora: JSON

## 3.3. createArticle
    - kreira model Article
    - zahtijeva administratorske privilegije
    - putanja: /newUser
    - parametar: podaci za administratora
    - tip metode: POST
    - tip odgovora: JSON

## 3.4. deleteArticle
    - briše model Article ciji id odgovara id-u  u URL-u
    - zahtijeva administratorske privilegije 
    - putanja: /deleteUser/[user_id]
    - parametar: user_id - id korisnika koji se briše
    - tip metode: DELETE
    - tip odgovora: JSON

## 3.5 updateArticle
    - ažurira podatke modela Article
    - zahtijeva da korisnik  bude prijavljen na sistem 
    - putanja: /updateUser/[user_id]
    - parametar: podaci za korisnika tipa User
    - tip metode: PUT
    - tip odgovora: JSON

# 4. Question_Kontroler

## 4.1. getQuestion
    - vraća model Question u JSON obliku
    - zahtijeva da je korisnik prijavljen na sistem
    - putanja: /questions/getQuestion/[question_id]
    - parametar: question_id
    - tip metode: GET
    - vraća JSON

## 4.2. getArticles
    - vraća sve modele Questions
    - zahtijeva da je korisnik prijavljen na sistem 
    - putanja: /question/getQuestions
    - tip metode: GET
    - tip odgovora: JSON

## 4.3. createQuestion
    - kreira model Question
    - zahtijeva da korisnik bude prijavljen na sistem
    - putanja: /questions/newQuestion
    - parametar: parametri za model Question
    - tip metode: POST
    - tip odgovora: JSON

## 4.4. deleteQuestion
    - briše model Question
    - zahtijeva da korisnik bude prijavljen na sistem 
    - putanja: /questions/deleteQuestion/[question_id]
    - parametar: question_id - id pitanja koje se briše
    - tip metode: DELETE
    - tip odgovora: JSON

## 4.5 updateQuestion
    - ažurira podatke za model Question
    - zahtijeva da korisnik bude prijavljen na sistem 
    - putanja: /qestion/updateQuestion/[question_id]
    - parametar: parametri modela Question
    - tip metode: PUT
    - tip odgovora: JSON

# 5. Artisan_Kontroler

## 5.1. getArtisan
    - vraća model Artisan u JSON obliku
    - zahtijeva da je korisnik prijavljen na sistem
    - putanja: /artisans/getArtisan/[artisan_id]
    - parametar: artisan_id
    - tip metode: GET
    - vraća JSON

## 5.2. getArticles
    - vraća sve modele tipa Article
    - zahtijeva da je korisnik prijavljen na sistem 
    - putanja: /artisans/getArtisans
    - tip metode: GET
    - tip odgovora: JSON

## 5.3. createArticle
    - kreira model Artisan
    - zahtijeva da korisnik bude prijavljen na sistem
    - putanja: /artisans/newArtisan
    - parametar: parametri za model Artisan
    - tip metode: POST
    - tip odgovora: JSON

## 5.4. deleteArtisan
    - briše model Artisan
    - zahtijeva da korisnik bude prijavljen na sistem 
    - putanja: /artisans/deleteArtisans/[artisan_id]
    - parametar: artisan_id - artisan_id objekta koji se briše
    - tip metode: DELETE
    - tip odgovora: JSON

## 5.5 updateArtisan
    - ažurira podatke za model Artisan
    - zahtijeva da korisnik bude prijavljen na sistem 
    - putanja: /artisans/updateArtisan/[artisan_id]
    - parametar: parametri modela Artisan
    - tip metode: PUT
    - tip odgovora: JSON

# 6. Discount_Kontroler

## 6.1. getDiscount
    - vraća model Discount u JSON obliku
    - zahtijeva da je korisnik prijavljen na sistem
    - putanja: /discounts/getDiscount/[discount_id]
    - parametar: discount_id
    - tip metode: GET
    - vraća JSON

## 6.2. getDiscounts
    - vraća sve modele tipa Discount
    - zahtijeva da je korisnik prijavljen na sistem 
    - putanja: /discounts/getDiscounts
    - tip metode: GET
    - tip odgovora: JSON

## 6.3. createDiscount
    - kreira model Discount
    - zahtijeva da korisnik bude prijavljen na sistem
    - putanja: /discounts/newDiscount
    - parametar: parametri za model Discount
    - tip metode: POST
    - tip odgovora: JSON

## 6.4. deleteDiscount
    - briše model Discount
    - zahtijeva da korisnik bude prijavljen na sistem 
    - putanja: /discounts/deleteDiscount/[discount_id]
    - parametar: discount_id - discount_id objekta koji se briše
    - tip metode: DELETE
    - tip odgovora: JSON

## 6.5 updateDiscount
    - ažurira podatke za model Discount
    - zahtijeva da korisnik bude prijavljen na sistem 
    - putanja: /discounts/updateDiscount/[discount_id]
    - parametar: parametri modela Discount
    - tip metode: PUT
    - tip odgovora: JSON

# 7. QuestionResponse_Kontroler

## 7.1. getQuestionResponse
    - vraća model QuestionResponse u JSON obliku
    - zahtijeva da je korisnik prijavljen na sistem
    - putanja: /questionResponses/getQResponse/[qresponse_id]
    - parametar: qresponse_id
    - tip metode: GET
    - vraća JSON

## 7.2. getQuestionResponses
    - vraća sve modele tipa QuestionResponse
    - zahtijeva da je korisnik prijavljen na sistem 
    - putanja: /questionResponses/getQResponses
    - tip metode: GET
    - tip odgovora: JSON

## 7.3. createQuestionResponse
    - kreira model QuestionResponse
    - zahtijeva da korisnik bude prijavljen na sistem
    - putanja: /questionResponses/newQResponse
    - parametar: parametri za model QuestionResponse
    - tip metode: POST
    - tip odgovora: JSON

## 7.4. deleteQuestionResponse
    - briše model QuestionResponse
    - zahtijeva da korisnik bude prijavljen na sistem 
    - putanja: /questionResponses/deleteQuestionResponse/[qresponse_id]
    - parametar: qresponse_id - qresponse_id objekta koji se briše
    - tip metode: DELETE
    - tip odgovora: JSON

## 7.5 updateQuestionResponse
    - ažurira podatke za model QuestionResponse
    - zahtijeva da korisnik bude prijavljen na sistem 
    - putanja: /questionResponses/updateQResponse/[qresponse_id]
    - parametar: parametri modela QuestionResponse
    - tip metode: PUT
    - tip odgovora: JSON

# 8. ArticleType_Kontroler

## 8.1. getArticleType
    - vraća model ArticleType u JSON obliku
    - zahtijeva da je korisnik prijavljen na sistem
    - putanja: /articleTypes/getArticleType/[articletype_id]
    - parametar: articletype_id
    - tip metode: GET
    - vraća JSON

## 8.2. getArticleTypes
    - vraća sve modele tipa ArticleType
    - zahtijeva da je korisnik prijavljen na sistem 
    - putanja: /articleTypes/getArticleType
    - tip metode: GET
    - tip odgovora: JSON

## 8.3. createArticleType
    - kreira model ArticleType
    - zahtijeva da korisnik bude prijavljen na sistem
    - putanja: /articleTypes/newArticleType
    - parametar: parametri za model ArticleType
    - tip metode: POST
    - tip odgovora: JSON

## 8.4. deleteArticleType
    - briše model ArticleType
    - zahtijeva da korisnik bude prijavljen na sistem 
    - putanja: /articleTypes/deleteArticleType/[articletype_id]
    - parametar: articletype_id - articletype_id objekta koji se briše
    - tip metode: DELETE
    - tip odgovora: JSON

## 8.5 updateArticleType
    - ažurira podatke za model ArticleType
    - zahtijeva da korisnik bude prijavljen na sistem 
    - putanja: /articleTypes/updateArticleType/[articletype_id]
    - parametar: parametri modela ArticleType
    - tip metode: PUT
    - tip odgovora: JSON

# 9. Request_Kontroler

## 9.1. getRequest
    - vraća model Request u JSON obliku
    - zahtijeva da je korisnik prijavljen na sistem
    - putanja: /requests/getRequest/[request_id]
    - parametar: request_id
    - tip metode: GET
    - vraća JSON

## 9.2. getRequests
    - vraća sve modele tipa Request
    - zahtijeva da je korisnik prijavljen na sistem 
    - putanja: /requests/getRequests
    - tip metode: GET
    - tip odgovora: JSON

## 9.3. createRequest
    - kreira model Request
    - zahtijeva da korisnik bude prijavljen na sistem
    - putanja: /requests/newRequest
    - parametar: parametri za model Request
    - tip metode: POST
    - tip odgovora: JSON

## 9.4. deleteRequest
    - briše model Request
    - zahtijeva da korisnik bude prijavljen na sistem 
    - putanja: /requests/deleteRequest/[request_id]
    - parametar: request_id - request_id objekta koji se briše
    - tip metode: DELETE
    - tip odgovora: JSON

## 9.5 updateRequest
    - ažurira podatke za model Request
    - zahtijeva da korisnik bude prijavljen na sistem 
    - putanja: /requests/updateRequest/[request_id]
    - parametar: parametri modela Request
    - tip metode: PUT
    - tip odgovora: JSON

# 10. RequestResponse_Kontroler

## 10.1. getRequestResponse
    - vraća model RequestResponse u JSON obliku
    - zahtijeva da je korisnik prijavljen na sistem
    - putanja: /requestResponses/getRequestResponse/[requestresponse_id]
    - parametar: requestresponse_id
    - tip metode: GET
    - vraća JSON

## 10.2. getRequestResponse
    - vraća sve modele tipa RequestResponse
    - zahtijeva da je korisnik prijavljen na sistem 
    - putanja: /requestResponses/getRequestResponses
    - tip metode: GET
    - tip odgovora: JSON

## 10.3. createRequestResponse
    - kreira model RequestResponse
    - zahtijeva da korisnik bude prijavljen na sistem
    - putanja: /requestResponses/newRequestResponse
    - parametar: parametri za model RequestResponse
    - tip metode: POST
    - tip odgovora: JSON

## 10.4. deleteRequestResponse
    - briše model RequestResponse
    - zahtijeva da korisnik bude prijavljen na sistem 
    - putanja: /requestResponses/deleteRequestResponse/[requestresponse_id]
    - parametar: requestresponse_id - requestresponse_id objekta koji se briše
    - tip metode: DELETE
    - tip odgovora: JSON

## 10.5 updateRequestResponse
    - ažurira podatke za model RequestResponse
    - zahtijeva da korisnik bude prijavljen na sistem 
    - putanja: /requestResponses/updateRequestResponse/[requestresponse_id]
    - parametar: parametri modela Request
    - tip metode: PUT
    - tip odgovora: JSON

