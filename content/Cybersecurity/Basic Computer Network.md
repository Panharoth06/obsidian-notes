
# Networking - Part I

---
## OSI Model

> [!question] 
>### តើ OSI Model គឺជាអ្វី

>![images](https://cf-assets.www.cloudflare.com/slt3lc6tev37/6ZH2Etm3LlFHTgmkjLmkxp/59ff240fb3ebdc7794ffaa6e1d69b7c2/osi_model_7_layers.png)

**OSI (Open Systems Interconnection)** គឺជា conceptual model មួយដែលបង្កើតឡើងដោយអង្គការ **International Organization for Standardization (ISO)**។ គោលបំណងរបស់វាគឺដើម្បីអនុញ្ញាត communication systems ផ្សេងៗគ្នាអាច communicate គ្នាបាន ដោយប្រើប្រាស់ **Protocol** ស្តង់ដាររួមមួយ។

និយាយឱ្យស្រួលស្តាប់ទៅគឺ OSI ផ្តល់នូវស្តង់ដារមួយ ដើម្បី systems ផ្សេងគ្នាអាចធ្វើការទំនាក់ទំនងគ្នាបានដោយរលូន។

យើងអាចចាត់ទុក OSI Model ថាជា universal language សម្រាប់ **Computer Networking**។ វាដំណើរការដោយផ្អែកលើ Concept នៃការបំបែក communication system ទៅជា **7 Abstract Layer** ដែល Layer នីមួយៗតម្រៀបពីលើគ្នាជាជាន់ៗ។

Layer នីមួយៗនៅក្នុង OSI Model ទទួលខុសត្រូវលើការងារ (Specific job) ជាក់លាក់មួយ ហើយធ្វើការ **Communicate** ជាមួយ Layer ដែលនៅខាងលើ និងខាងក្រោមវា។

នៅក្នុងបរិបទ Security ការវាយប្រហារ **DDoS attacks** តែងតែ **Target** ទៅលើ Layer ជាក់លាក់នៃ Network connection៖

- **Application Layer Attacks:** គឺសំដៅវាយប្រហារទៅលើ **Layer 7** (ជា Layer លើគេបង្អស់ ដូចជា HTTP Request ជាដើម)។

- **Protocol Layer Attacks:** គឺ Target ទៅលើ **Layer 3** (Network Layer) និង **Layer 4** (Transport Layer)។



> [!question] 
>### ហេតុអ្វីបានជា OSI Model សំខាន់
>

ទោះបីជា **Modern Internet** បច្ចុប្បន្នមិន Follow តាម OSI Model ទាំងស្រុង (ដោយវាប្រើ **TCP/IP Model** ដែលសាមញ្ញជាង) ក៏ដោយ ប៉ុន្តែ OSI នៅតែមានសារៈសំខាន់បំផុតសម្រាប់ធ្វើ **Network Troubleshooting**។

មិនថាជា Case តូចតាចដូចជា User ម្នាក់ចូល Internet តាម Laptop មិនកើត ឬ Case ធំដូចជា **Website Down** សម្រាប់ User រាប់ពាន់នាក់នោះទេ, OSI Model ជួយយើងក្នុងការ **Break down** និង **Isolate** (បំបែករក) ឫសគល់នៃបញ្ហា។

ចំណុចសំខាន់គឺ៖ បើយើងអាច **Narrow down** បញ្ហាថានៅលើ Layer ជាក់លាក់ណាមួយបាន យើងនឹងចំណេញពេល ហើយកាត់បន្ថយការងារដែលមិនចាំបាច់ (Unnecessary work) បានយ៉ាងច្រើន។


> [!question] 
>### What are the 7 layers of the OSI Model?

#### 7. The application layer
   ![image](https://cf-assets.www.cloudflare.com/slt3lc6tev37/2rcDKpr4WLqoyAZ7GDKkyJ/7cab96402de7ac5465b86e617da3da4e/osi_model_application_layer_7.png)
   នេះគឺជា Layer តែមួយគត់ដែលធ្វើការ **Interact** ផ្ទាល់ជាមួយ data របស់ user។ Software Application ផ្សេងៗដូចជា Web Browsers ឬ Email Clients ត្រូវពឹងផ្អែកលើ Application Layer នេះដើម្បីចាប់ផ្តើមការធ្វើ Communication។
   
   ចំណុចដែលត្រូវយល់ឱ្យច្បាស់គឺ៖ **Client Software** (ដូចជា Chrome ឬ Outlook) មិនមែនជាផ្នែកមួយនៃ Application Layer នោះទេ។ ផ្ទុយទៅវិញ Application Layer responsible លើ **Protocols** និងការ **Manipulate Data** ដែល Software ទាំងនោះប្រើប្រាស់ ដើម្បីបង្ហាញទិន្នន័យដែលមានន័យ (Meaningful data) ទៅកាន់ User។
   
   **ឧទាហរណ៍នៃ Protocols នៅ Layer នេះ៖**
   - **HTTP/HTTPS:** ប្រើសម្រាប់ Web browsing។
   - **SMTP:** (Simple Mail Transfer Protocol) គឺជា Protocol មួយដែលអនុញ្ញាតឱ្យមានការធ្វើ Email Communication។


#### 6. The Presentation Layer

![image](https://cf-assets.www.cloudflare.com/slt3lc6tev37/19L86neKKT8srUkOSe4rf7/ff4c91c94a1790651df7b48433913f59/osi_model_presentation_layer_6.png)

Layer នេះមានតួនាទីចម្បងក្នុងការរៀបចំ Data ដើម្បីឱ្យ Application Layer អាចយកទៅប្រើប្រាស់បាន។ និយាយឱ្យខ្លី **Layer 6** ធ្វើឱ្យ Data មានភាព "Presentable" (អាចបង្ហាញបាន) សម្រាប់ Application យកទៅ **Consume**។

Presentation Layer ទទួលខុសត្រូវលើការងារសំខាន់ៗចំនួន ៣ គឺ៖ **Translation**, **Encryption**, និង **Compression**។


