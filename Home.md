
Homework #3
Spring Boot를 활용하여 Product에 대한 CRUD 메소드를 제공하는 REST API를 구현하라.

조건)
* Database 이름: helloProductDB-학번, 예) helloProductDB-191111
* Product Table 이름: productTable
* data.sql를 이용하여 미리 10개 이상의 Product 생성
* Spring Security 기능은 사용하지 않음
* Postman을 활용하여 API 요청 및 응답 메시지를 보일 것

<조건 만족한 캡처 사진>

![](https://user-images.githubusercontent.com/44543397/85853435-78cc2b80-b7ed-11ea-9687-21aa90c371e1.png)
![](https://user-images.githubusercontent.com/44543397/85853442-7b2e8580-b7ed-11ea-85a7-6d2562d09acf.png)
![](https://user-images.githubusercontent.com/44543397/85853449-7d90df80-b7ed-11ea-80c0-c7f2890fe5c7.png)

# 1.Main URL: http://localhost:9090/api/v1/
![](https://user-images.githubusercontent.com/44543397/85853455-808bd000-b7ed-11ea-8fd3-5d24d3e05281.png)

# 2. API method
-Create/Add(POST): create new product 
-POST http://localhost:9090/api/v1/products

![](https://user-images.githubusercontent.com/44543397/85853463-82559380-b7ed-11ea-857e-9895c4c40167.png)
![](https://user-images.githubusercontent.com/44543397/85853471-841f5700-b7ed-11ea-8e1e-80f7c1b19e0d.png)



-Retrieve/Get (GET):
-Get full list of products: http://localhost: 9090/api/v1/products
-Get details of products with id=N: http://localhost:8080/api/v1/products/{id}

![](https://user-images.githubusercontent.com/44543397/85853480-8681b100-b7ed-11ea-8565-1675b7f95599.png)
![](https://user-images.githubusercontent.com/44543397/85853484-884b7480-b7ed-11ea-9740-8eeec0f67f54.png)

Fetch all products of a category: http://localhost:9090/api/v1/products/category/{category}

![](https://user-images.githubusercontent.com/44543397/85853488-8a153800-b7ed-11ea-863f-af3a79e1e5f0.png)

# 3.Spring Boot의 actuator를 활용하여 Products REST API에 대한 URL Mapping 정보를 캡 쳐해서 보여라.
![](https://user-images.githubusercontent.com/44543397/85853491-8b466500-b7ed-11ea-846b-b14f437b89d6.png)






