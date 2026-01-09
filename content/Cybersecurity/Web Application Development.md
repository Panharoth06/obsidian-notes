> [!info] 
>Web Application Development:

Channim: Frontend Fundamental, Backend Fundamental
Pisethi: Database & Data Layer
Ratha: Authentication & Sessions
Panharoth: APIs, and Client-Server Communication 

draft:
**What is?**
___
REST មកពីពាក្យថា **RE**presentational **S**tate **T**ransfer គឺជា architectural style មួយសម្រាប់ distributed hypermedia systems។ លោក ​Roy Fielding បានណែនាំអោយស្គាល់ដំបូងនៅក្នុងឆ្នាំ 2000 នៅក្នុង PhD research paper របស់គាត់។ ចាប់តាំងពីពេលនេាះមក វាក៏ត្រូវបានគេបានប្រើប្រាស់ច្រើនក្នុងការបង្កើត web-based APIs (_Application Programming Interfaces_)។

**Why REST?**
___
Because blabla


> [!info] 
>**APIs** 

What is an API? - តើ API គឺជាអ្វី?
___
API ឬ **​A**pplication **P**rogramming **I**interface គឺជា set of rules ឬ protocols ដែលអនុញ្ញាត្តអោយ software applications ធ្វើការទំនាក់ទំនងជាមួយនឹងគ្នា ដើម្បី exchange data, features និង functionality។ 

APIs simplify និង accelerate application និង software development ដោយអនុញ្ញាត្តអោយ developers ធ្វើការ integrate data, services និង capabilities ចេញពី applications ផ្សេងទៀតជាជាង developing from scratch។ 

APIs ត្រូវបាន ​predefined interfaces ដែល share តែ data និង functions  ដែលចាំបាច់ប៉ុណ្ណោះសម្រាប់ specific queries។ Servers មិនចាំបាច់ក្នុងការ expose data ទាំងមូលទេ។ APIs អាចអោយ systems exchange data ជាក់លាក់ទៅតាមការ request ណាមួយ។ ឧ.ទា៖
```json
GET /weather/current?city=phnom_penh
```

```json
{
  "city": "Phnom Penh",
  "temperature": 32
}
```

វារក្សា ឬ លាក់ internal system details ដែលធ្វើអោយ attackers ពិបាកក្នុងវាយប្រហារ system របស់យើង។


Why do we need APIs?
___
API ផ្តល់នូវការទំនាក់ទំនងរវាងប្រព័ន្ធ Software ប្រកបដោយប្រសិទ្ធភាព និងសុវត្ថិភាព។ វាជួយឱ្យ Developer អាចប្រើប្រាស់មុខងារដែលមានស្រាប់ឡើងវិញ (Reuse), តភ្ជាប់ Platform ផ្សេងៗគ្នា, ធ្វើឱ្យការងារដំណើរការដោយស្វ័យប្រវត្តិ (Automate), និងបង្កើត Application ដែលអាច Scale បាន និងមានលក្ខណៈជា Module។ និយាយទៅ API ដើរតួជាអ្នកកណ្តាលដែល handle request និង response រវាង Client និង Server ដោយមិនចាំបាច់ expose ព័ត៌មានពី system ខាងក្នុងទេ។


When do we use APIs?
___
គេប្រើ API នៅពេលដែល Software Component ត្រូវការ connect គ្នា, share data ឬ service ឆ្លង Platform, ឬមួយចង់ extend app ដោយប្រើ tool ខាងក្រៅ។ API សំខាន់ខ្លាំងណាស់សម្រាប់ធ្វើ Automation និងធ្វើឱ្យការ interact គ្នារវាង App, Service និង Device ដើរដោយរលូន។ ក្រុមហ៊ុនមួយចំនួនធំក៏បាន expose API ដើម្បីឱ្យ third-party developer អាច build លើ service របស់គេ និង drive innovation ថ្មីៗផងដែរ។


How does an API work?
___
![[Pasted image 20251125164018.png]]
(https://media.excellentwebworld.com/wp-content/uploads/2024/09/27063320/How-Does-an-API-Work.webp)

API Consumer បោះ Request តាម Internet ទៅកាន់ API Endpoint ដោយដាក់ Parameters ចូលផង។ API នឹង Validate និង Process Request នោះ ហើយ forward ទៅ Web/Application Server។ Server ដំណើរការ Logic ហើយបើចាំបាច់ វានឹងទាក់ទង Database ដើម្បី fetch ឬ update data។ ពេលចប់ Server នឹង return result មកវិញតាម API ដែល format Response—ជាធម្មតាជា JSON ឬ XML—រួច send ទៅ Client វិញ តាម HTTP/HTTPS។


- REST Principles 
	![[Pasted image 20251126005321.png]]
	(https://media2.dev.to/dynamic/image/width=1280,height=720,fit=cover,gravity=auto,format=auto/https%3A%2F%2Fdev-to-uploads.s3.amazonaws.com%2Fuploads%2Farticles%2Fizer07hlynkz9l87j74n.webp)

	What is REST?
		REST  (**RE**presentational **S**tate **T**ransfer) គឺជា Architectural Style ដែលត្រូវបានណែនាំដោយលោក Roy Fielding ក្នុងសារណារបស់គាត់នៅឆ្នាំ ២០០០។ វាបានកំណត់គោលការណ៍សម្រាប់ការ Design Networked Application ជាពិសេសគឺ Web API។ REST ផ្ដោតសំខាន់លើការចាត់ទុកអ្វីៗទាំងអស់ជា Resource ដែលអាច Access បានតាមរយៈ Uniform URL និងចាត់ចែងដោយប្រើប្រាស់ HTTP Method ស្តង់ដារ (ដូចជា GET, POST, PUT, និង DELETE)។ វាសង្កត់ធ្ងន់លើ Stateless Communication ដែលមានន័យថា Request នីមួយៗត្រូវមានព័ត៌មានគ្រប់គ្រាន់សម្រាប់ Server ដោយមិនពឹងផ្អែកលើ Session State ឡើយ។ REST ក៏ជំរុញឱ្យប្រើប្រាស់ Format ទិន្នន័យដូចជា JSON ដើម្បីឱ្យ System មានភាពសាមញ្ញ និងងាយស្រួល Scale។ ដោយសារគោលការណ៍ទាំងនេះហើយ ទើប REST ក្លាយជាវិធីសាស្ត្រដ៏ពេញនិយមបំផុតសម្រាប់បង្កើត Modern Web API។
		
	REST ប្រើ Core Principle បីគឺ Resources, Endpoints, និង HTTP Methods ដើម្បី define របៀបដែល Client interact ជាមួយ System។ 
	
	**Resources** គឺ represent ទិន្នន័យក្នុង System ដូចជា Users ឬ Products។ វាកំណត់ដោយ URI និងអាចជា Collection ឬ Item តែមួយ។ 
	**Endpoints** គឺជា URL ដែល expose resource ទាំងហ្នឹង។ វាមាន structure ច្បាស់លាស់ ដោយប្រើ plural noun និង nesting ដូចជា /customers/1/orders ចឹង។ 
	**HTTP Methods** គឺកំណត់ action លើ Resource៖
	- **GET** – ទាញយក Data
	- **POST** – Create ថ្មី
	- **PUT** – Update ទាំងអស់ (Full replace)
	- **PATCH** – Update តែមួយផ្នែក (Partial)
	- **DELETE** – Remove ចោល
	
	គោលការណ៍ទាំងនេះបង្កើតបានជា API Design ដែលមានសង្គតិភាពនិងងាយស្រួលយល់។ វិធីសាស្ត្រនេះធ្វើឱ្យ RESTful System ងាយស្រួល Scale, Integrate និង Maintain។


* API Request និង Response ជាធម្មតាប្រើប្រាស់ **JSON** ឬ **XML** ជា Data Format។

	**JSON (JavaScript Object Notation)** មានលក្ខណៈស្រាល (Lightweight) ងាយស្រួលអាន និងមានរចនាសម្ព័ន្ធជា Key-Value Pairs។ វាគាំទ្រប្រភេទ Data ទូទៅដូចជា Strings, Numbers, Booleans, Arrays និង Objects។ JSON មានទំហំតូច (Compact) បញ្ជូនលឿន និងអាចធ្វើសមាហរណកម្ម (Integrate) ជាមួយ JavaScript បានយ៉ាងល្អ ដែលធ្វើឱ្យវាក្លាយជាស្តង់ដារសម្រាប់ **RESTful API** ភាគច្រើន។

	**JSON Example**
	**Request:**  
	`GET /employees`

	**Response (JSON):**
	
```json
{
	"employees": [
		{ "first_name": "John", "last_name": "Doe" },
	    { "first_name": "Anna", "last_name": "Smith" },
	    { "first_name": "Peter", "last_name": "Jones" }
	]
}
```

**XML (Extensible Markup Language)** ប្រើប្រាស់រចនាសម្ព័ន្ធបែប Tag-based ដែលមានលក្ខណៈលម្អិតច្រើន (Verbose)។ វា support complex data និងមាន strong validation ជាមួយ Schema។ XML មានសមត្ថភាពខ្លាំង ប៉ុន្តែទាមទារ Bandwidth និង Processing ខ្ពស់ជាង ដូច្នេះវាច្រើនតែប្រើនៅក្នុង Enterprise System ឬពេលត្រូវការ Strict Structure ប៉ុណ្ណោះ។

**XML Example**
**Request:**  
`GET /employees`

**Response (XML)**

``` XML
<employees>
  <employee>
    <firstName>John</firstName>
    <lastName>Doe</lastName>
  </employee>
  <employee>
    <firstName>Anna</firstName>
    <lastName>Smith</lastName>
  </employee>
  <employee>
    <firstName>Peter</firstName>
    <lastName>Jones</lastName>
  </employee>
</employees>
```

Format ទាំងពីរអាចអានបានដោយមនុស្សនិងម៉ាស៊ីន ប៉ុន្តែ **JSON** ត្រូវបានគេនិយមប្រើជាងនៅក្នុង Modern API ព្រោះវាសាមញ្ញជាង តូចជាង និងលឿនជាង។ Client និង Server ធ្វើការកំណត់ Format នេះតាមរយៈ Header ដូចជា `Accept` និង `Content-Type`។


**API Authentication** គឺប្រើសម្រាប់ verify ថា Client ហ្នឹងជាអ្នកណា និង control ថាគេ access អីបានខ្លះ។ Method សំខាន់ៗមាន៖

**API Keys** ជា simple token ផ្ញើតាម request (ក្នុង header ឬ query params)។ វាស្រួល implement តែអត់សូវ secure ខ្លាំងទេ ហើយក៏អត់ support user-level permission ដែរ។ បើអត់ប្រើ HTTPS អាចត្រូវគេ sniff ឬ intercept បាន។

**Bearer Tokens** អាហ្នឹង secure ជាង ដោយប្រើ Token (ភាគច្រើន **JWT**) ដែល issue ឱ្យពេល Login បានជោគជ័យ។ Client ត្រូវដាក់ក្នុង Header `Authorization: Bearer <token>`។ Token ហ្នឹងមាន info របស់ user និង permission ស្រាប់ វាមាន expire time និងជា stateless ធ្វើឱ្យស្រួល scale និង revoke វិញ។

**OAuth 2.0 (Open Authorization)** គឺជាស្តង់ដារមួយដែលអនុញ្ញាតឱ្យ Application ឬ Website មួយអាចចូល **Access Resource** ដែលរៀបចំដោយ Service ផ្សេងទៀត ដោយមានការអនុញ្ញាតពី User។ វាបានជំនួស OAuth 1.0 កាលពីឆ្នាំ ២០១២ ហើយក្លាយជា Industry Standard សម្រាប់ការ Authorization Online។ 
OAuth 2.0 គឺឱ្យ Client App ធ្វើ Action មានកំណត់បាន ដោយប្រើ **Access Token** ដោយមិនចាំបាច់ expose **Credentials** ពិតរបស់ User ទេ។ វាជួយ Protect User តែនៅតែអាច Control Access បាន។
ទោះបីគេប្រើច្រើនលើ Web ក៏ដោយ ក៏ OAuth 2.0 Define ពីរបៀបដែល **Delegated Access** ត្រូវដំណើរការលើ Client ប្រភេទផ្សេងៗគ្នាដែរ ដូចជា Browser App, Server-side App, Mobile App, និង Devices ដែល input រាង limited ដូចជា Smart TV។


**CRUD** នៅក្នុង APIs គឺជា Action មូលដ្ឋានសម្រាប់គ្រប់គ្រងទិន្នន័យ (Manage data) ដែលមានដូចជា៖ **C**reate (បង្កើត), **R**ead (អាន/ទាញយក), **U**pdate (កែប្រែ), និង **D**elete (លុប)។ នៅក្នុង **RESTful APIs** សកម្មភាពទាំងនេះត្រូវបានផ្គូផ្គង (Map) ទៅនឹង **HTTP methods** ដូចខាងក្រោម៖

### 1. Create (បង្កើត)

ប្រើប្រាស់ **POST** ដើម្បីបង្កើត Resource ថ្មី។

- **ឧទាហរណ៍៖** `POST /users` ដោយភ្ជាប់ទិន្នន័យ User នៅក្នុង **Request body** ដើម្បីបង្កើត User ថ្មីម្នាក់។
    

### 2. Read (អាន/ទាញយក)

ប្រើប្រាស់ **GET** ដើម្បីទាញយក (Retrieve) Resources។

- **ឧទាហរណ៍៖**
    
    - `GET /users` ត្រឡប់បញ្ជី Users ទាំងអស់មកវិញ (Return all users)។
        
    - `GET /users/{id}` ត្រឡប់ទិន្នន័យរបស់ User ជាក់លាក់ណាមួយមកវិញ។
        

### 3. Update (កែប្រែ)

ប្រើប្រាស់ **PUT** ឬ **PATCH** ដើម្បីកែប្រែទិន្នន័យដែលមានស្រាប់។

- **PUT:** ប្រើសម្រាប់ជំនួស Resource ទាំងមូល (Replace entire resource)។
    
    - **ឧទាហរណ៍៖** `PUT /users/{id}` ផ្ញើទិន្នន័យ User object ថ្មីទាំងមូលទៅជំនួសអាចាស់។
        
- **PATCH:** ប្រើសម្រាប់ Update តែ Fields មួយចំនួនប៉ុណ្ណោះ (Partial update)។
    
    - **ឧទាហរណ៍៖** `PATCH /users/{id}` ផ្ញើតែទិន្នន័យដែលចង់កែប៉ុណ្ណោះ (ឧទាហរណ៍ កែតែឈ្មោះ ឬលេខទូរស័ព្ទ)។
        

### 4. Delete (លុប)

ប្រើប្រាស់ **DELETE** ដើម្បីលុប Resource ចោល។

- **ឧទាហរណ៍៖** `DELETE /users/{id}` លុប User ដែលបានកំណត់នោះចេញពីប្រព័ន្ធ។
    

---

**សរុបមក៖** ប្រតិបត្តិការទាំងនេះបង្កើតបានជា Pattern មួយច្បាស់លាស់និងមានស្តង់ដារសម្រាប់ការធ្វើការជាមួយទិន្នន័យនៅក្នុង REST APIs។ ជាធម្មតា **Endpoints** នឹងផ្តល់នូវការចូលប្រើទាំងលក្ខណៈ **Collections** (ឧ. `/users`) និងលក្ខណៈ **Individual items** (ឧ. `/users/123`) ដោយភាគច្រើនប្រើប្រាស់ **JSON** សម្រាប់ការបញ្ជូនទិន្នន័យក្នុង Request និង Response។



នៅក្នុង REST APIs, **Request Parameters** គឺជាមធ្យោបាយដែល Client ប្រើដើម្បីផ្ញើទិន្នន័យទៅកាន់ Server។ យើងអាចបែងចែកវាជា ៣ ប្រភេទធំៗដូចខាងក្រោម៖

### 1. Query Strings

នេះគឺជា Key-value pairs ដែលត្រូវបានបន្ថែមទៅខាងក្រោយ URL បន្ទាប់ពីសញ្ញាសួរ (`?`)។

- **ការប្រើប្រាស់៖** ពេញនិយមបំផុតសម្រាប់ធ្វើ **Filtering**, **Sorting**, **Pagination**, ឬ **Searching**។
    
- **លក្ខណៈពិសេស៖** អាចមើលឃើញនៅក្នុង URL (Visible in URL) និងជាទូទៅប្រើជាមួយ **GET** requests។
    
- **ឧទាហរណ៍៖** `/users?status=active&sort=asc`
    
    > ត្រង់នេះ `status` និង `sort` គឺជា Query parameters។


Here is the translation in **developer-friendly Khmer**.

I have maintained the technical structure while using common terms that developers use in Cambodia (e.g., keeping "Query Strings," "Filtering," "Payload" in English/Khmerglish).

---

នៅក្នុង REST APIs, **Request Parameters** គឺជាមធ្យោបាយដែល Client ប្រើដើម្បីផ្ញើទិន្នន័យទៅកាន់ Server។ យើងអាចបែងចែកវាជា ៣ ប្រភេទធំៗដូចខាងក្រោម៖

### 1. Query Strings

នេះគឺជា Key-value pairs ដែលត្រូវបានបន្ថែមទៅខាងក្រោយ URL បន្ទាប់ពីសញ្ញាសួរ (`?`)។

- **ការប្រើប្រាស់៖** ពេញនិយមបំផុតសម្រាប់ធ្វើ **Filtering**, **Sorting**, **Pagination**, ឬ **Searching**។
    
- **លក្ខណៈពិសេស៖** អាចមើលឃើញនៅក្នុង URL (Visible in URL) និងជាទូទៅប្រើជាមួយ **GET** requests។
    
- **ឧទាហរណ៍៖** `/users?status=active&sort=asc`
    
    > ត្រង់នេះ `status` និង `sort` គឺជា Query parameters។

### 2. Path Parameters

គេក៏អាចហៅថា **URL parameters** ឬ **Route parameters** ផងដែរ។ ពួកវាគឺជាផ្នែកមួយនៃ URL path តែម្ដង និងប្រើសម្រាប់កំណត់សម្គាល់ Resource ជាក់លាក់ណាមួយ (Specific resource)។

- **ការកំណត់៖** នៅក្នុង API definition គេដាក់វានៅក្នុង `{ }` ប៉ុន្តែនៅពេល Request ជាក់ស្តែង គេជំនួសវាដោយតម្លៃពិត (Actual value)។
    
- **ឧទាហរណ៍៖** `/users/{userId}` នឹងក្លាយទៅជា `/users/1234`
    
    > ដើម្បីចូលទៅយកទិន្នន័យ User ដែលមាន ID `1234`។
    

### 3. Request Bodies

នេះគឺជាទិន្នន័យដែលផ្ញើនៅក្នុង **Body** នៃ **POST**, **PUT**, ឬ **PATCH** requests។

- **ការប្រើប្រាស់៖** ប្រើសម្រាប់ផ្ញើទិន្នន័យដែលមានលក្ខណៈស្មុគស្មាញ (Complex data) ឬមានទំហំធំ (Larger payloads) សម្រាប់បង្កើត (Create) ឬកែប្រែ (Update) Resources។
    
- **Format:** ភាគច្រើនប្រើទម្រង់ជា **JSON** ឬ XML។
    
- **ឧទាហរណ៍ JSON Body** (សម្រាប់បង្កើត User ថ្មី)៖
    
    JSON
    
```json  
 {
    "username": "jdoe",
    "email": "jdoe@example.com"
}
```
    
---

### Best Practices

ដើម្បីឱ្យការទំនាក់ទំនងរវាង Client និង API មានប្រសិទ្ធភាព៖

1. ប្រើ **Query Strings** សម្រាប់ Filter និង Search។
    
2. ប្រើ **Path Parameters** សម្រាប់ Identify Resource (ដូចជា ID ជាដើម)។
    
3. ប្រើ **Request Bodies** សម្រាប់ផ្ញើទិន្នន័យដែលត្រូវ Create ឬ Update។

___
## Keywords

- **Authorization:** Translated as **"ការអនុញ្ញាត"** (Permission/Granting access). This is different from **Authentication** ("ផ្ទៀងផ្ទាត់អត្តសញ្ញាណ" - Verifying identity).
    
- **Access Token:** Keep as **"Access Token"**. This is the key that the client uses to prove the user granted permission.
    
- **Credentials:** Translated as **"Credentials"** ឬ **"លិខិតសម្គាល់"** (Formal). This primarily refers to the username/password.
    
- **Delegated Access:** Translated as **"Delegated Access"** ឬ **"ការចូល Access ដែលត្រូវបានប្រគល់សិទ្ធិ"** (Formal). The simple meaning is one app accessing resources _on behalf of_ the user, without the user having to log in again.
    
- **Expose:** Translated as **"បង្ហាញ"** ឬ **"Expose"**. In security, it means revealing sensitive information in a way that can be intercepted.
