
<img width="790" height="682" alt="Screenshot 2026-03-04 at 12 27 49" src="https://github.com/user-attachments/assets/1892c891-b117-436c-b0fd-0fe0b57a45aa" />
<img width="222" height="697" alt="Screenshot 2026-03-04 at 12 28 20" src="https://github.com/user-attachments/assets/3e6df2c5-4e3e-454f-94af-4b57c8e2a189" />
<img width="591" height="687" alt="Screenshot 2026-03-04 at 13 31 31" src="https://github.com/user-attachments/assets/28858e5f-c6e7-45ef-bab2-b0ad2ff6e6c4" />
<img width="387" height="320" alt="Screenshot 2026-03-04 at 12 30 44" src="https://github.com/user-attachments/assets/44a9f958-b0d2-4fda-883c-04e03a5bd130" />
 
Example paragraph:
This is the flowchart for the booking system and outlines the entire booking process. It includes checks to ensure that double bookings do not occur and that all the required fields are filled in. the flowchart also handles edge case, such as confirming the availability of the selected date and time, displaying an error if the chosen time is unavailable. The flowchart ensures an efficient and user-friendly booking process. The website will feature a simple, hassle free booking system allowing customers to schedule solar panel and EV charger installations as well as consultations with energy experts therefore I made the process as simple as possible. 

Data Dictionaries 
This section outlines the key data requirements for the platform, including the variables, data structures and data types used in essential features of the website such as user authentication and the booking system. 

User Authentication
<p style="margin: 1.1px 0.0px 1.6px 1.1px; font: 16.0px Times; color: #45b53e; min-height: 19.0px"><span style="letter-spacing: -0.1px"><b></b></span><br></p>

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


<p style="margin: 0.0px 0.0px 0.0px 0.0px; font: 14.0px Times; min-height: 18.0px"><span style="letter-spacing: -0.1px"></span><br></p>
<br class="Apple-interchange-newline">

Booking system
<p style="margin: 1.1px 0.0px 1.6px 1.1px; font: 16.0px Times; color: #45b53e; min-height: 19.0px"><span style="letter-spacing: -0.1px"><b></b></span><br></p>

Field name | Data type | Description | Validation rules/ constraints | Example
-- | -- | -- | -- | --
booking_id | INT | Unique identifier for each booking | PRIMARY KEY, AUTO_INCREMENT | 106
user_id | INT | This links the booking to a registered user | FOREIGN KEY | 102
service_type | ENUM | The type of services that can be booked (solar panel and EV charger installations or consultation s) | NOT NULL, must be one of the services in the dropdown | consultatio ns
booking_dat e | DATE | The date of the scheduled service | NOT NULL, must be a valid date (yyyy:mm:dd) | 2025-04-05
booking_tim e | TIME | The time of the scheduled service | NOT NULL, must be a valid time (hh: mm: ss) | 14:27:00
booking_stat us | ENUM | The status of the booking | Must be one of: ’pending’, ’cancelled or ‘confirmed’ | Confirmed
created_at | TIMESTA MP | The timestamp of when the booking was made | DEFAULT CURRENT_TIMESTA MP | 2025-03-13 10:48:00


<p style="margin: 5.8px 0.0px 0.0px 0.0px; font: 14.0px Times; min-height: 18.0px"><span style="letter-spacing: -0.1px"></span><br></p>
<br class="Apple-interchange-newline">


Example for visual interface design layout will be:

This section covers the key visual elements of the proposed website such as the colour scheme, fonts and overall layout. The goal is to create a design that is not only visually appealing but also user friendly, helping the website meet its purpose, by focusing on a clean and modern style with easy-to-follow design principals. The aim is to make sure that the site is both attractive and easy to use, these visual choices are carefully made to complement the websites functionality and improve the overall user experience.


Homepage
Colour schemes, fonts and text sizes:
Main colours:
	•	Green (background for the navigation bar and footer)
	•	black (text)
	•	another shade of green for the buttons Fonts:
	•	Roboto for regular text
	•	Roboto bold for the bold text in wireframe Text sizes:
	•	Headings will use larger sizes for prominence
	•	Body text in standard size for readability
Hover effects:
	•	Buttons: background colour will lighten on hover to provide subtle visual feedback
	•	Links: links will change colour to a lighter shade on hover to enhance interactivity


Images of the designs:

<img width="1435" height="652" alt="Screenshot 2026-03-04 at 13 52 02" src="https://github.com/user-attachments/assets/11deef8a-466b-43ec-939b-ad9c97d075c5" />
<img width="1416" height="648" alt="Screenshot 2026-03-04 at 13 53 36" src="https://github.com/user-attachments/assets/d16812d7-e9ca-4fb5-af2a-dd926c0ccf70" />
<img width="1387" height="649" alt="Screenshot 2026-03-04 at 13 54 20" src="https://github.com/user-attachments/assets/1d468418-af55-40df-8925-dbbfd3288bfe" />
<img width="1388" height="613" alt="Screenshot 2026-03-04 at 13 55 05" src="https://github.com/user-attachments/assets/61d1f8f1-1a50-4d5a-a953-59a24b8d2c6a" />
<img width="1401" height="626" alt="Screenshot 2026-03-04 at 13 56 46" src="https://github.com/user-attachments/assets/a622faca-e5cc-4b7c-b73b-399d48039e09" />
<img width="1393" height="614" alt="Screenshot 2026-03-04 at 13 57 29" src="https://github.com/user-attachments/assets/e5409ac2-5ea7-4ddf-a2d2-d1a2df7dcd12" />
<img width="1396" height="653" alt="Screenshot 2026-03-04 at 13 59 07" src="https://github.com/user-attachments/assets/2db3e23c-fb5f-4cc3-aae6-44950de798d5" />
<img width="988" height="602" alt="Screenshot 2026-03-04 at 14 01 15" src="https://github.com/user-attachments/assets/212fac7d-ee7c-45f4-bd46-02084eaef334" />
<img width="892" height="513" alt="Screenshot 2026-03-04 at 14 01 45" src="https://github.com/user-attachments/assets/783e0890-76a2-4fad-a9b7-18e3bd9e785d" />

