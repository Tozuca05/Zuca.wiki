# Deliverable #1 – MVC Architecture

## 1. Team Logo
![WhatsApp Image 2024-09-24 at 11 50 55](https://github.com/user-attachments/assets/42b944b8-411e-4551-8416-315714dd95f5)
![WhatsApp Image 2024-09-24 at 11 50 56](https://github.com/user-attachments/assets/bb6b3115-f8b1-46e0-98b1-925f1fd9c69c)

*Zuca Store Team*

Our team identity is represented by the logo above. It symbolizes the spirit of our project, focusing on the creation of an efficient and user-friendly clothing store application. Just as clothing is a statement of personal style, our project reflects our team's creativity and organization.

## 2. Final Verbal Model
**Project Description:**  
Zuca Store is an online clothing store that not only offers a seamless shopping experience for customers but also enhances it by recommending a playlist based on the tags (styles) of the purchased clothing items. The goal is to integrate music recommendations to create a more personalized and enjoyable shopping experience.

**Scope:**  
The scope of this project includes developing two main sections: one for end-users (customers) to browse and buy products, and one for administrators to manage the product catalog, process orders, and handle customer inquiries. Additionally, the project involves an innovative feature where playlists are recommended to users based on the tags associated with the clothes in their order.

**Actors Involved:**
- **Customer (End User):** Can browse the store, add products to the cart, and place orders. After purchasing, they will receive a music playlist recommendation based on the tags of the garments they purchased.
- **Administrator:** Can manage products (CRUD operations), process orders, manage playlists, and view sales data.

**Project Benefits:**
- A smooth and efficient user experience for customers looking to shop for clothing online.
- A unique feature that enhances customer engagement by providing music playlist recommendations linked to the styles and tags of the clothing they buy.
- A powerful admin panel for managing product inventory, orders, and playlists efficiently.

## 3. Class Diagram
Below is the class diagram that represents the core business models of Zuca Store, focusing on the relationships between models such as `Garment`, `Order`, `User`, and `Playlist`.

![WhatsApp Image 2024-07-29 at 10 58 26 (1)](https://github.com/user-attachments/assets/7c1eaf84-b6fc-4e49-b8a1-1b78538d8ad7)

**Main Classes:**
- **User:** Represents customers and administrators, managing user roles, authentication, and user-specific data such as orders.
- **Order:** Represents customer orders, including details like total amount, creation date, and the list of items purchased. An order is directly associated with a playlist recommendation.
- **Item:** Each order contains multiple items (products), including details such as quantity and product.
- **Garment (Product in database):** Represents the clothing items available in the store, including attributes such as price, description, image, and tag (style/category).
- **Tag:** Tags classify garments, allowing users to browse or filter based on style or category. Tags are also used to generate playlist recommendations.
- **Playlist:** Linked to an order, playlists contain music that complements the tags of the garments in the order, enriching the customer's post-purchase experience.

## 4. Architecture Diagram
The diagram below illustrates the MVC architecture for Zuca Store, showing the interaction between the client, server, and the database.

![diagramazuca drawio](https://github.com/user-attachments/assets/a6c36116-90d6-46bb-bd0a-569842506cd0)


**Explanation:**
- **Model (M):** Handles the data of the application (e.g., `Garment`, `Order`, `User`, and `Playlist` models), ensuring data is correctly stored and retrieved from the database. This includes associating garments with tags and recommending playlists based on those tags.
- **View (V):** Responsible for displaying the user interface. Customers will see the product listings, their cart, and the playlists generated after purchasing. Administrators will manage the product inventory, orders, and playlists.
- **Controller (C):** Manages the logic and processes user input. It connects the views to the models and updates both based on user interactions. The controller also handles the logic for playlist generation based on the tags associated with the garments in an order.

