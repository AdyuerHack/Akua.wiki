# 1. Introduction

### 1.1. Product Perspective
Akua is a web platform aimed at tourists who want to explore a city independently, in a personalized and optimized way. Our goal is to provide relevant information tailored to the user's interests, budget, and time, using artificial intelligence to generate tourist routes, site recommendations, activities, and cost estimates. Unlike traditional travel agencies, Akua puts total control in the hands of the traveler, allowing them to decide how to live their experience.


### 1.2. Product Functions
- **Enter location, travel dates, and budget.**

- **Automatically generate personalized tourist routes with AI.**

- **Recommendations for sites, activities, and restaurants based on interests and location.**

- **Estimate total expenses per route or activity.**

- **View optimized maps and distances.**

- **Reviews and ratings from other travelers.**

- **Include lesser-known places and events to promote more diverse tourism.**
### 1.3. User Characteristics
Our target audience is foreign tourists who want to explore Colombia independently, avoiding rigid and generic itineraries. They are expected to have basic knowledge of web browsing and the use of digital tools, as Akua will be designed to be intuitive and easy to use, even for those with little experience in online travel planning.
### 1.4. Limitations
- **Internet connectivity:** the platform will require a stable connection to display maps, generate routes, and access up-to-date information.

- **Data availability:** the accuracy of the recommendations will depend on the information available in the integrated sources.

- **User autonomy:** the experience will depend on the tourist's willingness to follow or adapt the recommendations offered by the system.

- **Language:** Initially, the product will be available in Spanish and English, with the possibility of expanding to other languages in the future.

---

# 2. References
The development of this project involves expenses associated with the use of APIs and Google Maps to obtain location data, distances, and estimated times. These costs will be determined by the number of requests made and the volume of data processed.

In terms of development, we will use the following technologies:
- **Django**
 https://docs.djangoproject.com/es/5.0/
- **HTML**
 https://developer.mozilla.org/es/docs/Web/HTML
- **CSS**
 https://developer.mozilla.org/es/docs/Web/CSS
- **JavaScript**
 https://developer.mozilla.org/es/docs/Web/JavaScript
---

# 3. Specific Requirements

### 3.1. Functions
- **FN01** - If the user is not registered, then the system must allow new users to register.
- **FN02** - The web application should handle errors by providing clear and useful error messages.
- **FN03** - The web application must be consistent in all its typography, using the same font family and size hierarchy.
- **FN04** - The website should include essential information that is visible at a glance: estimated price, time required, average rating, and distance from the user's current location.
- **FN05** - The website should display interactive maps that clearly show the location of each point of interest, restaurant, and recommended activity.
- **FN06** - The web application should handle errors by providing clear and useful error messages.
- **FN07** - The web application must be consistent in all its typography, using the same font family and size hierarchy.
- **FN08** - The website should include essential information that is visible at a glance: estimated price, time required, average rating, and distance from the user's current location.
- **FN09** - The website should display interactive maps that clearly show the location of each point of interest, restaurant, and recommended activity.
- **FN10** - The web application should handle errors by providing clear and useful error messages.
- **FN11** - The web application must be consistent in all its typography, using the same font family and size hierarchy.
- **FN12** - The website should include essential information that is visible at a glance: estimated price, time required, average rating, and distance from the user's current location.
- **FN13** - The website should display interactive maps that clearly show the location of each point of interest, restaurant, and recommended activity.
- **FN14** - The web application should handle errors by providing clear and useful error messages.
- **FN15** - The web application must be consistent in all its typography, using the same font family and size hierarchy.
- **FN16** - The website should include essential information that is visible at a glance: estimated price, time required, average rating, and distance from the user's current location.
- **FN17** - The website should display interactive maps that clearly show the location of each point of interest, restaurant, and recommended activity.
- **FN18** - The web application should handle errors by providing clear and useful error messages.
- **FN19** - The web application must be consistent in all its typography, using the same font family and size hierarchy.
- **FN20** - The website should include essential information that is visible at a glance: estimated price, time required, average rating, and distance from the user's current location.

### 3.2. Usability Requirements 
- **US01** - The website should display interactive maps that clearly show the location of each point of interest, restaurant, and recommended activity.
- **US02** - The web application should handle errors by providing clear and useful error messages.
- **US03** - The web application must be consistent in all its typography, using the same font family and size hierarchy.
- **US04** - The website should include essential information that is visible at a glance: estimated price, time required, average rating, and distance from the user's current location.
### 3.3. Logical Database Requirements
- **DB01** - All user profiles in the database must have a unique username to ensure data integrity and avoid duplicate accounts.
- **DB02** - The user entity must be related to the routes entity in a 1-to-many relationship, since a user can have up to 10 routes at a time.
- **DB03** - Users will be able to access their saved routes, as they can consult them at any time.
- **DB04** - Passwords stored in the database must be encrypted using encryption algorithms to protect confidential user information.

### 3.4. Constraints
Akua is designed as an adaptable web platform, designed to offer an optimal experience on both desktop computers and mobile devices. The latest versions of selected technologies and libraries will be used, ensuring they are kept up to date to guarantee security, performance, and compatibility. We must also consider our own time and human resource limitations, which means prioritizing the product's key features: personalized route generation, integration with Google Maps, AI recommendations, and cost estimation. Secondary tasks will only be implemented once the main functionality is complete.

---

# 4. Video