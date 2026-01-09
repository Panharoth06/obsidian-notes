---
tags:
  - Cyberattack
  - Cybersecurity
  - HackingTools
  - HackingTechnique
share_link: https://share.note.sx/zv058s5h#DqQsajrkbp4YCR2adpZHmXEdy/2lLnWw8hPUjExqxds
share_updated: 2025-12-04T14:53:47+07:00
---

> [!important] 
># Hacking or Attack technique

> [!question] 
>### What is hacking/attack technique in Cybersecurity? 

**Hacking** ឬ **Attack Technique** គឺជាវិធីសាស្ត្រជាក់លាក់ដែល Attacker ប្រើប្រាស់ដើម្បីទម្លុះចូលក្នុង System ឬបង្កការខូចខាត។ បច្ចេកទេសទាំងនេះគឺជាធាតុផ្សំមូលដ្ឋានគ្រឹះ (Building blocks) នៃការធ្វើ Cyberattack។

  ចំពោះ **Security Frameworks** (ឧទាហរណ៍ដូចជា **MITRE ATT&CK**) គេធ្វើការចងក្រងបច្ចេកទេសទាំងនេះទៅតាមដំណាក់កាល (Stages) នីមួយៗនៃការវាយប្រហារ—ចាប់ពីជំហានដំបូងដែល Hacker ចាប់ផ្តើម រហូតដល់ការវាយលុកសម្រេច។ ការធ្វើបែបនេះជួយឱ្យ **Defenders** (អ្នកការពារប្រព័ន្ធ) ដឹងថាពួកគេគួរតាមដានមើលអ្វី (Log analysis) និងរៀបចំវិធានការទប់ស្កាត់យ៉ាងដូចម្តេច។

____

> [!question]  
>### What are the types of hacking techniques in the context of Cybersecurity? Explain each type (How it worked, and affected the victims)?

### **ប្រភេទសំខាន់ៗនៃបច្ចេកទេសវាយប្រហារ (Core Types of Hacking Techniques)**

បច្ចេកទេស Hacking អាចត្រូវបានចាត់ថ្នាក់ជាទូទៅដោយផ្អែកលើគោលបំណងដែលពួកគេចង់សម្រេច និងផ្នែកនៃប្រព័ន្ធដែលពួកគេមានបំណងជ្រៀតចូល។

---

## **1. បច្ចេកទេសស៊ើបអង្កេត និងស្កេន (Reconnaissance and Scanning Techniques)**

បច្ចេកទេសទាំងនេះត្រូវបានប្រើប្រាស់នៅក្នុងដំណាក់កាលដំបូងនៃការវាយប្រហារ ដើម្បីប្រមូលព័ត៌មានអំពីគោលដៅ មុនពេលបើកការវាយប្រហារជាចម្បង។

- **របៀបដែលវាដំណើរការ៖** អ្នកវាយប្រហារប្រមូលទិន្នន័យតាមបែបអកម្ម (Passive) ឬ សកម្ម (Active)។
    
    - **Passive Reconnaissance:** ពាក់ព័ន្ធនឹងការស្វែងរកព័ត៌មានដែលមានជាសាធារណៈ (ដូចជាគេហទំព័រក្រុមហ៊ុន, បណ្តាញសង្គម, WHOIS lookups) ដែលជារឿយៗហៅថា **Open Source Intelligence (OSINT)**។
    
    - **Active Reconnaissance:** ពាក់ព័ន្ធនឹងការធ្វើអន្តរកម្មដោយផ្ទាល់ជាមួយបណ្តាញគោលដៅ ដូចជាការប្រើប្រាស់ Network Scanners ដើម្បីកំណត់អត្តសញ្ញាណកុំព្យូទ័រដែលកំពុងដំណើរការ (live hosts), ច្រកដែលបើក (open ports), កំណែប្រព័ន្ធប្រតិបត្តិការ (OS versions), និងសេវាកម្មដែលកំពុងដំណើរការ។

![Image of Reconnaissance](https://imgs.search.brave.com/zeTwNdzn7qxTX7NWKckV62WqjC2HtCFhyRETFBFKBvo/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly93d3cu/Y2xvdWRkZWZlbnNl/LmFpL3dwLWNvbnRl/bnQvdXBsb2Fkcy8y/MDI0LzA2L1R5cGVz/LW9mLVJlY29ubmFp/c3NhbmNlLWluLUN5/YmVyc2VjdXJpdHku/anBn)
- **ផលប៉ះពាល់លើជនរងគ្រោះ៖** ដោយសារការស៊ើបអង្កេតភាគច្រើនមិនមានការរំខានខ្លាំង (ជាពិសេស OSINT) វាច្រើនតែមិនមានផលប៉ះពាល់ភ្លាមៗដល់ប្រតិបត្តិការរបស់ជនរងគ្រោះឡើយ។ ទោះជាយ៉ាងណាក៏ដោយ ការស៊ើបអង្កេតដែលជោគជ័យផ្តល់ឱ្យអ្នកវាយប្រហារនូវទិន្នន័យចាំបាច់—ដូចជាអ៊ីមែលបុគ្គលិកដែលមានសុពលភាព, កំណែសេវាកម្មដែលមិនទាន់បានជួសជុល (unpatched versions), ឬរចនាសម្ព័ន្ធបណ្តាញ—ដើម្បីបង្កើតការវាយប្រហារដែលមានប្រសិទ្ធភាពខ្ពស់ (ឧទាហរណ៍៖ ការបន្លំតាមអ៊ីមែល ឬ **Spear-phishing** និងការកេងចំណេញលើចន្លោះប្រហោង)។ ជនរងគ្រោះមិនដឹងថាពួកគេកំពុងត្រូវបានឃ្លាំមើលទេ ដែលនេះជាហេតុធ្វើឱ្យការការពារមានការលំបាក។


---

## **2. បច្ចេកទេសនៃការកេងចំណេញចន្លោះប្រហោង/ការប្រតិបត្តិកូដ (Exploitation/Code Execution Techniques)**

នេះគឺជាដំណាក់កាលដែលអ្នកវាយប្រហារប្រើប្រាស់ចន្លោះប្រហោង (Vulnerability) ដើម្បីទទួលបានសិទ្ធិចូលប្រើ ឬគ្រប់គ្រងប្រព័ន្ធដោយគ្មានការអនុញ្ញាត។

- **របៀបដែលវាដំណើរការ៖** អ្នកវាយប្រហារបញ្ជូន Payload ដែលបានបង្កើតយ៉ាងសម្រិតសម្រាំងទៅកាន់ប្រព័ន្ធគោលដៅ។ Payload នេះត្រូវបានរចនាឡើងដើម្បីរំលោភបំពានលើចំណុចខ្សោយ (ដូចជា Buffer overflow, កំហុស Logic, ឬការមិនបានត្រួតពិនិត្យទិន្នន័យដែលបញ្ចូល ឬ Input validation) នៅក្នុងកម្មវិធី ឬប្រព័ន្ធប្រតិបត្តិការ។ ការកេងចំណេញដែលជោគជ័យ បង្ខំឱ្យប្រព័ន្ធដំណើរការកូដរបស់អ្នកវាយប្រហារ ដែលផ្តល់ឱ្យពួកគេនូវការគ្រប់គ្រងជំហានដំបូង។

- **ផលប៉ះពាល់លើជនរងគ្រោះ៖** ប្រព័ន្ធត្រូវបាន Compromised ដែលជារឿយៗបណ្តាលឱ្យមាន **Remote Code Execution (RCE)**។ នៅចំណុចនេះ Attacker ទទួលបានសិទ្ធិចូលប្រើ Shell (Command line) ទៅកាន់ម៉ាស៊ីនដែលឆ្លងមេរោគ។ នេះគឺជាការជ្រៀតចូលដ៏សំខាន់ វាអនុញ្ញាតឱ្យ Attacker download tools បន្ថែម បង្កើតការតភ្ជាប់ជាអចិន្ត្រៃយ៍ (set up persistence) និងចាប់ផ្តើមដំណាក់កាលក្រោយការវាយប្រហារដើម្បីផ្លាស់ទីក្នុងបណ្តាញ។១


---

## **3. បច្ចេកទេសគេចវេស និងរក្សាវត្តមាន (Evasion and Persistence Techniques)**

បន្ទាប់ពីការជ្រៀតចូលដំបូង អ្នកវាយប្រហារត្រូវធានាថាការចូលប្រើរបស់ពួកគេនៅតែដំណើរការ បើទោះបីជាប្រព័ន្ធត្រូវបាន Reboot ឬមានការស្កេនសុវត្ថិភាពក៏ដោយ ហើយសកម្មភាពរបស់ពួកគេនៅតែត្រូវបានលាក់បាំង។

- **របៀបដែលវាដំណើរការ៖**
    
    - **Evasion (ការគេចវេស):** អ្នកវាយប្រហារប្រើបច្ចេកទេសដើម្បីឆ្លងកាត់ការគ្រប់គ្រងសុវត្ថិភាពដូចជា Firewalls, Intrusion Detection Systems (IDS), និងកម្មវិធីកម្ចាត់មេរោគ (AV)។ នេះច្រើនតែពាក់ព័ន្ធនឹងការបម្លែង Payloads (Encoding), ការប្រើប្រាស់បណ្តាញទំនាក់ទំនងដែលបានអ៊ិនគ្រីប (ដូចជា HTTPS/TLS), ឬការប្រើប្រាស់ឧបករណ៍ប្រព័ន្ធស្របច្បាប់សម្រាប់គោលបំណងអាក្រក់ (បច្ចេកទេសនេះហៅថា **"Living off the Land"**)។
    
    - **Persistence (ការរក្សាវត្តមាន):** អ្នកវាយប្រហារកែប្រែប្រព័ន្ធដើម្បីរក្សាការចូលប្រើរបស់ពួកគេ។ វិធីសាស្រ្តទូទៅរួមមានការបង្កើត Scheduled tasks, ការកែប្រែ Registry នៅក្នុង Windows (ឧទាហរណ៍៖ "Run" keys), ការបន្ថែមគណនីអ្នកប្រើប្រាស់ថ្មី, ឬការដំឡើង **Rootkits** ដែលលាក់ឯកសារ និងដំណើរការ (Processes) ដែលមានគ្រោះថ្នាក់ពីប្រព័ន្ធប្រតិបត្តិការ។
    
- **ផលប៉ះពាល់លើជនរងគ្រោះ៖** ឧបករណ៍ឃ្លាំមើលសុវត្ថិភាពបរាជ័យក្នុងការរកឃើញការជ្រៀតចូលដែលកំពុងសកម្ម ដែលអនុញ្ញាតឱ្យអ្នកវាយប្រហារដំណើរការដោយសេរី និងជាញឹកញាប់ក្នុងរយៈពេលយូរ។ យន្តការ Persistence ធានាថា ទោះបីជាប្រព័ន្ធត្រូវបាន Reboot ឬ Session ត្រូវបានបញ្ចប់ក៏ដោយ ក៏អ្នកវាយប្រហារអាចចូលប្រើប្រព័ន្ធវិញបានយ៉ាងងាយស្រួល។

---

## **4. បច្ចេកទេសក្រោយការវាយប្រហារ/ការផ្លាស់ទីកាត់ទទឹង (Post-Exploitation/Lateral Movement Techniques)**

នៅពេលដែលអ្នកវាយប្រហារគ្រប់គ្រងម៉ាស៊ីនដំបូងបានហើយ ពួកគេមានបំណងពង្រីកការគ្រប់គ្រងរបស់ពួកគេទៅកាន់ទ្រព្យសម្បត្តិដែលមានតម្លៃខ្ពស់ផ្សេងទៀតនៅក្នុងបណ្តាញ។ សកម្មភាពនៃការរីករាលដាលពីកុំព្យូទ័រដំបូងនេះហៅថា **Lateral Movement**។

- **របៀបដែលវាដំណើរការ៖** អ្នកវាយប្រហារប្រើប្រាស់ម៉ាស៊ីនដែលត្រូវបានគ្រប់គ្រង ដើម្បីស្កេនបណ្តាញខាងក្នុង (Internal Network) ដែលជាធម្មតាមានការការពារតិចជាងផ្នែកខាងក្រៅ។ បន្ទាប់មកពួកគេប្រើប្រាស់ឧបករណ៍ និង Credentials ដែលលួចបាន ដើម្បីលោតទៅប្រព័ន្ធផ្សេងទៀត។ បច្ចេកទេសសំខាន់ៗរួមមាន៖
    
    - **Pass-the-Hash/Pass-the-Ticket:** ការប្រើប្រាស់ Hash នៃពាក្យសម្ងាត់ ឬ Kerberos tickets ដែលលួចបាន ដើម្បីផ្ទៀងផ្ទាត់ចូលទៅកាន់ Server ផ្សេងទៀតដោយមិនចាំបាច់ត្រូវការពាក្យសម្ងាត់ដើម (Plain-text)។
    
    - **Remote Services Abuse:** ការប្រើប្រាស់ពិធីការស្របច្បាប់ដូចជា Remote Desktop Protocol (RDP), Secure Shell (SSH), ឬ Windows Management Instrumentation (WMI) នៅលើម៉ាស៊ីនដែលត្រូវបានគ្រប់គ្រង ដើម្បីតភ្ជាប់ និងគ្រប់គ្រងប្រព័ន្ធផ្សេងទៀត។
    

![Image of lateral movement in network security](https://encrypted-tbn3.gstatic.com/licensed-image?q=tbn:ANd9GcSZm-0HyfP1naEgTZTMCB5U6VdG7tY9exoCfydPF_OYtrNkVHtKs4xEoU5fKY9k-viPU9ZESYpyyiRvCR3P2v770S4NCsv0NY9i1OcNNSQ8DafdJL4)


- **ផលប៉ះពាល់លើជនរងគ្រោះ៖** ការជ្រៀតចូលតូចមួយនៅដំណាក់កាលដំបូង វិវឌ្ឍយ៉ាងលឿនទៅជាការសម្របសម្រួលបណ្តាញទាំងមូល (Full-scale network compromise) ដោយឈានទៅដល់ Domain Controllers, ទិន្នន័យសំខាន់ៗ, និងកន្លែងចែករំលែកឯកសាររបស់ស្ថាប័ន។ នេះបង្កើនសក្តានុពលយ៉ាងខ្លាំងសម្រាប់ការលួចទិន្នន័យ ឬការរំខានធ្ងន់ធ្ងរ។


---

## **5. ផលប៉ះពាល់ និងបច្ចេកទេសទប់ស្កាត់សេវាកម្ម (Impact and Denial of Service Techniques)**

បច្ចេកទេសទាំងនេះតំណាងឱ្យគោលដៅចុងក្រោយនៃការវាយប្រហារជាច្រើន៖ ដើម្បីរំខានប្រតិបត្តិការរបស់ជនរងគ្រោះ បំផ្លាញទិន្នន័យ ឬគំរាមកំហែងទារប្រាក់។

- **របៀបដែលវាដំណើរការ៖**
    
    - **Data Exfiltration:** ការប្រមូលទិន្នន័យដែលមានតម្លៃខ្ពស់ និងផ្ទេរវាចេញពីបណ្តាញរបស់ស្ថាប័នទៅកាន់ Server ខាងក្រៅដែលគ្រប់គ្រងដោយអ្នកវាយប្រហារ។
    
    - **Data Encryption/Ransomware:** ការអ៊ិនគ្រីប (Encrypt) ឯកសារ និងមូលដ្ឋានទិន្នន័យសំខាន់ៗនៅលើម៉ាស៊ីនដែលត្រូវបានគ្រប់គ្រង ហើយទាមទារប្រាក់លោះសម្រាប់ការបំបែកកូដ (Decryption key)។
    
    - **Denial of Service (DoS/DDoS):** ការធ្វើឱ្យលើសសមត្ថភាពរបស់ប្រព័ន្ធគោលដៅ (ឧទាហរណ៍៖ Bandwidth, CPU, Memory) ដោយការបញ្ជូនសំណើនៃការតភ្ជាប់ ឬកញ្ចប់ទិន្នន័យយ៉ាងច្រើនសន្ធឹកសន្ធាប់ ធ្វើឱ្យសេវាកម្មមិនអាចប្រើប្រាស់បានសម្រាប់អ្នកប្រើប្រាស់ស្របច្បាប់។
    

![Image of DDoS attack diagram](https://encrypted-tbn0.gstatic.com/licensed-image?q=tbn:ANd9GcQjFYQGTgpwgI9So3edxPd1wxbFV09LfWx0ASdC4B5OKCHBQUVMtEJNivArC9IbLFnX8pDWknYEPMx2tiyqT3qtaVcnI1aUBqqkl9CVLgTo9VfZLFw)


- **ផលប៉ះពាល់លើជនរងគ្រោះ៖** នេះគឺជាដំណាក់កាលដែលមើលឃើញច្បាស់បំផុត និងអាចបង្កមហន្តរាយ។ ប្រតិបត្តិការអាជីវកម្មត្រូវបញ្ឈប់ ទិន្នន័យសំខាន់ៗត្រូវបានបាត់បង់ ឬបែកធ្លាយ ហើយការខូចខាតផ្នែកហិរញ្ញវត្ថុ និងកេរ្តិ៍ឈ្មោះមានកម្រិតធ្ងន់ធ្ងរ។ ក្នុងករណី DoS គេហទំព័រ កម្មវិធី និងការតភ្ជាប់បណ្តាញនឹងមិនអាចប្រើប្រាស់បានទាំងស្រុង។

---

> [!important] 
>## Malware Infections

> [!question] 
>### What are the flows and techniques that hackers used to infect victims’ machines? Describe each technique?

Flow ដំណើរការ និងបច្ចេកទេសដែល Hacker ប្រើដើម្បីវាយលុកម៉ាស៊ីនជនរងគ្រោះ អាចត្រូវបានចាត់ជាក្រុមធំៗ។ ខាងក្រោមនេះគឺជាការបកស្រាយលម្អិត៖

## 1. Social Engineering and Phishing

បច្ចេកទេសនេះពឹងផ្អែកលើការប្រើល្បិចចិត្តសាស្ត្រដើម្បីបញ្ឆោតជនរងគ្រោះឱ្យធ្វើការ Compromise security ដោយខ្លួនឯង។
ការវាយប្រហារប្រភេទនេះ **បង្កឱ្យមានភាគរយដ៏ច្រើននៃការជ្រៀតចូលដំបូងដោយជោគជ័យ (successful initial breaches)**។

- **Flow:** Hacker ផ្ញើសារបោកបញ្ឆោត (Email, Text, Social media) ដែលមាន **Malicious Link** ឬ Attachment ។ សារនោះត្រូវបានរៀបចំឡើងឱ្យមើលទៅស្របច្បាប់ ដើម្បីបង្ខំឱ្យជនរងគ្រោះធ្វើសកម្មភាព។

- **បច្ចេកទេស (Techniques):**
    
    - **Phishing:** ការវាយប្រហារទូទៅ (Generalized) ផ្ញើទៅមនុស្សច្រើន ដោយក្លែងបន្លំជាស្ថាប័នធំៗ (ធនាគារ, IT Department) ដើម្បីលួច **Credentials**។
    
    - **Spear Phishing:** ការវាយប្រហារនេះគឺជាការវាយប្រហារដែលមាន **គោលដៅច្បាស់លាស់** ទៅលើបុគ្គល ឬអង្គភាពជាក់លាក់ណាមួយ។ **Content** នៃអ៊ីមែលត្រូវបានបង្កើតឡើងយ៉ាងយកចិត្តទុកដាក់ ដោយប្រើប្រាស់ **ព័ត៌មានផ្ទាល់ខ្លួន** (Personal information) ដើម្បីបង្កើនភាពជឿជាក់ ដូចជាការយោងទៅលើកិច្ចប្រជុំ គម្រោង ឬចំណាប់អារម្មណ៍ផ្ទាល់ខ្លួននាពេលថ្មីៗនេះ។
    
    - **Whaling (C-Level Phishing):** ប្រភេទ **Spear Phishing** ដែលផ្តោតលើថ្នាក់ដឹកនាំជាន់ខ្ពស់ (Senior Executives)។
    
    - **Vishing (Voice Phishing) & Smishing (SMS Phishing):** ប្រើប្រាស់ការហៅទូរស័ព្ទ ឬសារខ្លីៗដើម្បីលួចព័ត៌មាន។
    
    - **Baiting:** ទុក USB drive ដែលមានមេរោគនៅកន្លែងសាធារណៈ ដើម្បីឱ្យជនរងគ្រោះយកទៅដោតចូលម៉ាស៊ីនធ្វើការ។

## 2. ការវាយលុកចន្លោះប្រហោងលើកម្មវិធីដែលបង្ហាញជាសាធារណៈ (Exploiting Public-Facing Application Vulnerabilities)

ប្រសិនបើស្ថាប័នមានប្រព័ន្ធដែលតភ្ជាប់ផ្ទាល់ទៅអ៊ីនធឺណិត ចន្លោះប្រហោងណាមួយនៅក្នុងប្រព័ន្ធនោះ អាចជាច្រកចូលដើម្បី Bypass Firewall និង Authentication។

- **Flow:** Hacker ធ្វើ **Reconnaissance** រកគោលដៅ (Web servers, VPNs, API gateways) បន្ទាប់មកប្រើ **Scanner** ឬ **public** **exploit code** ដើម្បីរកចន្លោះប្រហោងដែលគេស្គាល់។

- **បច្ចេកទេស (Techniques):**
    
    - **SQL Injection (SQLi):** បញ្ចូលកូដ **SQL** ដែលមានបំណងអាក្រក់ចូលក្នុង Input fields ដើម្បី Query ឬគ្រប់គ្រង Backend database (អាចនាំទៅដល់ Remote Code Execution (RCE) payload ឬ direct data theft)។
    
    - **Cross-Site Scripting (XSS):** Inject **Scripts** ចូលទៅក្នុង Website ដើម្បីដំណើរការលើ Browser របស់ User ដទៃ (លួច **Session cookies**)។
    
    - **Zero-Day Exploits:** វាយលុកចន្លោះប្រហោងដែល Vendor មិនទាន់ដឹង (Unpatched)។
    
    - **Known Vulnerability Exploitation:** វាយលុកចន្លោះប្រហោងដែល Patch មានហើយ តែ System របស់ជនរងគ្រោះមិនទាន់បាន Update (N-day vulnerability)។



## 3. Supply Chain Attacks

ការវាយប្រហារទៅលើក្រុមហ៊ុនតាមរយៈ Third-party provider ឬ Software ដែលមានសុវត្ថិភាពខ្សោយ។

- **Flow**: ជាជាងការ attacking the primary target។ Attackers compromises a vendor, software provider ឬ dependency ដែល target ជឿទុកចិត្ត និង integrates វាចូលទៅក្នុង systems ឬ products របស់គេ។

- **បច្ចេកទេស (Techniques):**
    
    - **Software Depeamperndency Ting:** Inject កូដដែលមានមេរោគចូលទៅក្នុង **Library** (Open-source/Proprietary) ដែលក្រុមហ៊ុន target ប្រើប្រាស់។
    
    - **Third-Party IT Compromise:** វាយលុក **Managed Service Provider (MSP)** ដែលមាន **Credentials** និង Remote Access ចូលទៅកាន់ Network របស់ target។


## 4. Drive-by Download និងការផ្សាយពាណិជ្ជកម្មដែលមានមេរោគ (Malvertising)

ជាវិធីសាស្ត្រ Passive ដែលជនរងគ្រោះត្រូវបាន Compromised គ្រាន់តែដោយការចូលមើល Website ប៉ុណ្ណោះ។

![[malvertising.jpg]]

- **Flow:** Hacker Compromise លើ Website ស្របច្បាប់ ឬប្រើ **Malicious Advertisements** (Malvertising)។ ពេលជនរងគ្រោះចូលមើល **Exploit Kit** នឹងស្កេនរក **Unpatched vulnerabilities** ក្នុង Browser ឬ Plugins។ បើរកឃើញ **Exploit Kit** នឹងទម្លាក់ និងដំណើរការ **Malware** ដោយស្វ័យប្រវត្តិ (No user interaction required)។

- **បច្ចេកទេស (Techniques):**
    
    - **Compromised Websites:** Inject កូដ **Exploit** លាក់ទុក (ជាញឹកញាប់ក្នុង **iframe**) ចូលទៅក្នុងគេហទំព័រពេញនិយម។
    
    - **Ad Network Abuse:** ទិញ Slot ផ្សាយពាណិជ្ជកម្មស្របច្បាប់ តែដាក់ **Payload** ដែលមានមេរោគជំនួសវិញ។

## 5. Leveraging Removable Media or Infected Local Hardware

បច្ចេកទេសដែលពឹងផ្អែកលើ Physical Access ឬប្រព័ន្ធ Hardware ដែលមិនទាន់បាន Patch។

- **Flow:** Hacker មាន Physical Access ទៅកាន់ទីតាំង ឬទាញយកប្រយោជន៍ពី System ដែលគេស្គាល់ថាមានចន្លោះប្រហោង ដើម្បីដោះដូរ **Payload** ចូលទៅក្នុង Host ដោយផ្ទាល់។

- **បច្ចេកទេស (Techniques):**
    
    - **Infected USB/CD:** ប្រើប្រាស់ media ខាងក្រៅ (external media) ដើម្បី Bypass Security Controls របស់ Network ទាំងស្រុង។
    
    - **Insider Threat:** បុគ្គលិក ឬអ្នកក្នុងស្ថាប័ន ប្រើប្រាស់ **Authorized Access** (សិទ្ធិចូលប្រើប្រាស់ដែលត្រូវបានអនុញ្ញាត) ដែលមានស្រាប់ ដើម្បីដំឡើង Malware ឬធ្វើការ **Exploit** ផ្ទៃក្នុង។


---

> [!important] 
>## Cybersecurity Defence Techniques for People

> [!info] 
>### របៀបការពារការវាយប្រហារតាមអ៊ីនធឺណិត (How to prevent cyberattacks)

ទោះបីជាមានវិធីសាស្ត្ររាប់ពាន់ក៏ដោយ ខាងក្រោមនេះគឺជាវិធានការសំខាន់ៗដែលអ្នកគួរអនុវត្ត៖

**១. ការបណ្តុះបណ្តាលការយល់ដឹងអំពី Phishing (Phishing Awareness Training)** អប់រំបុគ្គលិកឱ្យចេះសម្គាល់ និងរាយការណ៍អំពី Phishing។

- **Action:** ធ្វើការតេស្តសាកល្បង (Simulated phishing campaigns) ដោយផ្ញើ Email ក្លែងក្លាយទៅបុគ្គលិក ដើម្បីវាស់វែងលទ្ធផល និងបង្រៀនពួកគេឱ្យស្គាល់ទម្រង់នៃការបោកបញ្ឆោតថ្មីៗ។


**២. ធ្វើកូដនីយកម្មទិន្នន័យ (Encrypt Data)** ទិន្នន័យទាំងអស់ ទាំងការរក្សាទុកក្នុង Server (**Data at rest**) និងការបញ្ជូនតាមបណ្ដាញ (**Data in transit**) ត្រូវតែ Encrypt។

- **Benefit:** ទោះបីជា Hacker អាចស្ទាក់ចាប់ (Intercept) ឬលួចទិន្នន័យបាន ក៏ពួកគេមិនអាចអានបានដែរ (Unreadable) បើគ្មាន Key។


**៣. ការរកឃើញ Credentials ដែលបែកធ្លាយ (Compromised Credentials Detection)** ប្រើប្រាស់ **User and Entity Behavior Analytics (UEBA)** ដើម្បីកំណត់ Baseline នៃសកម្មភាពធម្មតា។

- **Monitoring:** តាមដានគណនី Admin ឬ Service accounts ដើម្បីមើលថាតើមានសកម្មភាពមិនប្រក្រតី (ដូចជាការ Share credentials ខុសទំនង) ឬសញ្ញានៃការធ្វើ **Lateral movement** ដែរឬទេ។


**៤. ប្រើប្រាស់ការផ្ទៀងផ្ទាត់ច្រើនជំហាន (Multi-Factor Authentication - MFA)** ដាក់ឱ្យប្រើ **MFA** នៅគ្រប់ប្រព័ន្ធទាំងអស់។

- **Why:** ការតម្រូវឱ្យមាន Tokens, Biometrics, ឬ OTP បន្ថែមពីលើ Password ជួយការពារប្រព័ន្ធ ទោះបីជា Hacker លួច Username/Password បានក៏ដោយ។


**៥. ការការពារ Ransomware (Ransomware Prevention)** បង្កើតផែនការ ៣ ចំណុច៖ កាត់បន្ថយ **Attack Surface**, ត្រៀមវិធានការកាត់បន្ថយផលប៉ះពាល់, និងធ្វើការ Debrief ដើម្បីបិទចន្លោះប្រហោង។

- **Response:** ក្រុមការងារត្រូវចេះ Rebuild systems, ធ្វើការ Quarantine (បំបែក) Endpoints ដែលឆ្លងមេរោគ និងប្តូរ Credentials ភ្លាមៗ។


**៦. ការការពារ Endpoint (Use Endpoint Protection)** ឧបករណ៍របស់ User (End-user devices) គឺជាគោលដៅញឹកញាប់បំផុត។

- **Integration:** ដំឡើងកម្មវិធី Endpoint Security និងភ្ជាប់វាទៅកាន់ប្រព័ន្ធ **SIEM** (Security Information and Event Management) ដើម្បីវិភាគការគំរាមកំហែងទូទាំងស្ថាប័ន។


**៧. ការការពារការវាយប្រហារ XSS (XSS Attack Prevention)** បង្កើត **Filtering Policy** សម្រាប់ទិន្នន័យដែលចូលមកពីក្រៅ (External data) ដើម្បីចាប់ Malicious scripts។

- **CSP:** ប្រើប្រាស់ **Content Security Policy (CSP)** ដើម្បីកំណត់បញ្ជីនៃ Trusted sources ដែលមានសិទ្ធិដំណើរការលើ Web applications របស់អ្នក។


**៨. កម្មវិធីស៊ើបអង្កេតការគំរាមកំហែង (Threat Intelligence Program)** បង្កើត Central Hub ដែលប្រមូលទិន្នន័យអំពីការគំរាមកំហែងដែលមានអាទិភាពខ្ពស់។

- **Automation:** ប្រើប្រាស់ Automation ដើម្បី Feed ទិន្នន័យទាំងនេះចូលទៅក្នុង Security devices ដោយមិនចាំបាច់ប្រើមនុស្ស ដើម្បីទប់ស្កាត់ការវាយប្រហារបានលឿន។


**៩. អនុវត្តបច្ចេកទេសបោកបញ្ឆោត (Deception Technologies)** ដាក់ពង្រាយ "Dummy" applications ឬ databases នៅក្នុង Network (ហៅថា **Honeypots**)។

- **Goal:** Hacker ដែលទម្លុះ Firewall ចូលមក នឹងត្រូវបានបោកឱ្យចូលទៅវាយប្រហារប្រព័ន្ធក្លែងក្លាយទាំងនេះ ដែលអនុញ្ញាតឱ្យក្រុម Security តាមដានសកម្មភាពរបស់ពួកគេដោយមិនប៉ះពាល់ដល់ Production systems។


![Image of honeypot architecture](https://encrypted-tbn2.gstatic.com/licensed-image?q=tbn:ANd9GcRMkhcjTj0kNrKNhGGauMM7TMRsZB19MkGYej5oi8PX9OrodJzFZaY1WG9ZfPuwz_Ck2W4RfFPkZBDMmkbphlkFJSmur1CsvdF_TkVzHNQRai3a9V0)


**១០. ដំណោះស្រាយគ្រប់គ្រងឧបករណ៍ចល័ត (MDM Solution)** ដោយសារការងារជាច្រើនធ្វើលើ Laptops និង Smartphones ហានិភ័យនៃការបាត់ ឬត្រូវគេលួចគឺខ្ពស់។

- **Control:** ឧបករណ៍ទាំងអស់គួរចុះឈ្មោះក្នុងប្រព័ន្ធ **MDM**។ បើបាត់ អាចធ្វើការ **Remote Wipe** (លុបទិន្នន័យពីចម្ងាយ) ដើម្បីកុំឱ្យអ្នកដទៃចូលមើលទិន្នន័យបាន។



# **FIRST: Why can firewalls/IDS/AV be bypassed at all?**

Because **every security control is basically a bouncer checking for suspicious behavior**.

And like any bouncer, they’re not perfect:

- They look for known bad patterns.
    
- They allow certain traffic because it’s “normal.”
    
- They trust valid tools, commands, and protocols.
    

Attackers exploit these assumptions.

---

# **1. BYPASSING FIREWALLS (Conceptual)**

Firewalls allow:

- ports like **80/443**
    
- protocols like **HTTP/HTTPS**
    
- traffic that looks normal
    

Firewalls block:

- weird ports
    
- unknown traffic
    
- suspicious spikes
    

### **Concept: Attackers hide inside allowed traffic.**

Real-world analogy:  
If a building only checks people entering through the back door, attackers just walk through the front like everyone else.

### Why it works:

- Firewalls _must_ allow normal protocols (like HTTPS).
    
- Encrypted traffic (TLS) means the firewall **can’t inspect the contents**.
    
- If traffic looks “normal” (same size, timing, headers), firewall can’t tell it’s malicious.
    

**So the bypass isn’t magic — it’s just hiding inside allowed pathways.**

---

# **2. BYPASSING IDS/IPS (Intrusion Detection)**

IDS looks for:

- patterns of attacks
    
- anomalies
    
- known exploit sequences
    
- weird payloads
    

### **Concept: Attackers avoid looking like an attack.**

IDS is like a guard who recognizes:

- robbers wearing ski masks
    
- people sprinting
    
- someone kicking doors
    

If you walk in calmly, smile, and hold a coffee, the guard doesn’t panic.

### How attackers avoid detection conceptually:

- Break malicious data into smaller, normal-looking pieces
    
- Use common formats (JSON, Base64, gzip)
    
- Keep traffic slow to avoid “spike” alerts
    
- Use normal browser-like headers
    

**Again: not magic — just blending into expected patterns.**

---

# **3. BYPASSING ANTIVIRUS (AV/EDR)**

AV looks for:

- known malicious signatures
    
- suspicious file behavior
    
- known malware structures
    

### **Concept: Attackers avoid doing anything that looks like malware.**

Analogy:  
AV is like checking luggage at the airport.  
If you carry a knife, you get caught.  
If you carry a pen, you walk through.

### High-level AV evasion ideas (non-actionable):

- Use legitimate system tools already on the machine  
    (So nothing “new” appears.)
    
- Avoid known malicious patterns  
    (AV can’t flag what it doesn’t recognize.)
    
- Stick to normal operations the OS already does  
    (No alarms get raised.)
    

This is what “Living off the Land” means:

- Using **legit system tools** (PowerShell, bash utilities, admin tools)
    
- So AV sees “normal OS activity,” not “malware doing malware things.”
    

AV can’t scream at the OS’s own tools.

---

# **4. Why Encryption or Encoding Helps (Safely Explained)**

When data is encrypted:

- Firewalls can’t read the inside
    
- IDS can’t see the malicious pattern
    
- Only the endpoint can decrypt it
    

### **Concept: If the guard can’t see inside the box, he can’t judge it.**

Encoding (Base64, JSON, etc.) doesn’t _hide_ malicious content by itself —  
it just changes the “shape” of data so it doesn’t match known signatures.

Not illegal.  
Just basic data transformation.