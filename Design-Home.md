
<img width="790" height="682" alt="Screenshot 2026-03-04 at 12 27 49" src="https://github.com/user-attachments/assets/1892c891-b117-436c-b0fd-0fe0b57a45aa" />
<img width="222" height="697" alt="Screenshot 2026-03-04 at 12 28 20" src="https://github.com/user-attachments/assets/3e6df2c5-4e3e-454f-94af-4b57c8e2a189" />
<img width="2940" height="1912" alt="Screenshot 2026-03-04 at 12 30 16" src="https://github.com/user-attachments/assets/023559e6-0198-414f-a021-cb167d195084" />
<img width="387" height="320" alt="Screenshot 2026-03-04 at 12 30 44" src="https://github.com/user-attachments/assets/44a9f958-b0d2-4fda-883c-04e03a5bd130" />
 Example paragraph:
This is the flowchart for the booking system and outlines the entire booking process. It includes checks to ensure that double bookings do not occur and that all the required fields are filled in. the flowchart also handles edge case, such as confirming the availability of the selected date and time, displaying an error if the chosen time is unavailable. The flowchart ensures an efficient and user-friendly booking process. The website will feature a simple, hassle free booking system allowing customers to schedule solar panel and EV charger installations as well as consultations with energy experts therefore I made the process as simple as possible. 

<p style="margin: 0.1px 0.0px 0.0px 0.0px; font: 12.0px Times; color: #45b53e"><b>Data</b><span style="letter-spacing: -0.1px"><b> Dictionaries</b></span></p>
<p style="margin: 1.6px 0.0px 0.0px 1.1px; font: 12.0px Times">Effective data design is essential for ensuring the functionality, security and efficiency of Rolsa Technologies’ digital platform. A well-structured data system enables smooth user authentication, secure data management and reliable<span style="letter-spacing: -0.2px"> </span>appointment<span style="letter-spacing: -0.3px"> </span>scheduling.<span style="letter-spacing: -0.2px"> </span>All<span style="letter-spacing: -0.1px"> </span>of<span style="letter-spacing: -0.1px"> </span>which<span style="letter-spacing: -0.1px"> </span>are<span style="letter-spacing: -0.2px"> </span>crucial<span style="letter-spacing: -0.1px"> </span>for<span style="letter-spacing: -0.1px"> </span>an<span style="letter-spacing: -0.2px"> </span>accessible<span style="letter-spacing: -0.2px"> </span>and user-friendly experience.</p>
<p style="margin: 8.1px 0.0px 0.0px 1.1px; font: 12.0px Times">This<span style="letter-spacing: -0.1px"> </span>section<span style="letter-spacing: -0.1px"> </span>outlines<span style="letter-spacing: -0.1px"> </span>the<span style="letter-spacing: -0.2px"> </span>key<span style="letter-spacing: -0.1px"> </span>data<span style="letter-spacing: -0.2px"> </span>requirements<span style="letter-spacing: -0.1px"> </span>for<span style="letter-spacing: -0.1px"> </span>the<span style="letter-spacing: -0.2px"> </span>platform,<span style="letter-spacing: -0.2px"> </span>including<span style="letter-spacing: -0.2px"> </span>the variables, data structures and data types used in essential features of the website such as user authentication and the booking system.</p>
<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px Times; min-height: 14.0px"><br></p>
<p style="margin: 1.1px 0.0px 1.6px 1.1px; font: 16.0px Times; color: #45b53e"><b>User</b><span style="letter-spacing: -0.2px"><b> </b></span><span style="letter-spacing: -0.1px"><b>Authentication</b></span></p>

Field Name | Data Type | Description | Validation/constraints | example
-- | -- | -- | -- | --
user_id | INT | Unique identifier for each user | PRIMARY KEY, AUTO-INCREMENT | 102
first_name | VARCHAR (50) | The users first name | NOT NULL | Ajae
last_name | VARCHAR (50) | The users last name | NOT NULL | Bushay
email | VARCHAR (100) | The users email | NOT NULL | ajbushay @gmail.c om
address | TEXT | The users home address | NULLABLE | 27 Regents Street, London
password | VARCHAR (250) | Stores users hashed password for authenticat ion | NOT NULL |  
created_at | TIMESTAMP | The timestamp for when the user created the account | DEFAULT CURRENT_TIMESTAM P | 2025-03- 18 12:38:00
updated_at | TIMESTAMP | The timestamp for the last update user made | AUTO_UPDATE ON CHANGES | 2025-03- 14 14:29:00


<p style="margin: 5.8px 0.0px 0.0px 0.0px; font: 14.0px Times; min-height: 18.0px"><span style="letter-spacing: -0.1px"></span><br></p>
<br class="Apple-interchange-newline">