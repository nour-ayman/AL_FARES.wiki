# Software Requirements Specification (SRS)
**Project Name:** Al-Fares Library Store  
**Version:** 1.0.0  
**Date:** December 11, 2025  

---

## 1. Introduction
### 1.1 Purpose
The purpose of this document is to define the functional and non-functional requirements for the **Al-Fares E-Commerce System**. This web application serves as a dedicated online library and supply store for university students, offering textbooks, engineering tools, and bags.

### 1.2 Scope
The system will provide a responsive web interface for:
- **Students** to browse products, manage a shopping cart, and place orders.
- **Admins** to manage product inventory and view customer orders.
The system will be built using **React.js** for the frontend and deployed via **Vercel**.

---

## 2. User Roles
| Role | Description |
| :--- | :--- |
| **Student (User)** | The primary end-user who browses the catalog, adds items to the cart, and places orders. |
| **Admin** | The manager responsible for adding new products, updating prices, and tracking orders. |

---

## 3. Functional Requirements (FR)
*These requirements define the specific behaviors and functions of the system.*

### 3.1 Authentication Module
| ID | Requirement Description | Priority |
| :--- | :--- | :--- |
| **FR-01** | The system shall allow users to **Login** using a valid email and password. | High |
| **FR-02** | The system shall provide error messages for invalid credentials (e.g., "Incorrect Password"). | High |
| **FR-03** | The system shall allow users to **Logout**, terminating their session securely. | High |

### 3.2 Navigation & UI
| ID | Requirement Description | Priority |
| :--- | :--- | :--- |
| **FR-04** | The system shall display a **Home Page** featuring three main categories: Textbooks, Bags, and Tools. | High |
| **FR-05** | The system shall provide a persistent **Navbar** containing links to Home, Cart, and Logout. | Medium |
| **FR-06** | The UI shall apply "Retro" styling (thick borders, hard shadows) consistent with the 80s/90s design theme. | Medium |

### 3.3 Product Browsing
| ID | Requirement Description | Priority |
| :--- | :--- | :--- |
| **FR-07** | The system shall allow users to view the **Textbooks Page** with a grid of available books. | High |
| **FR-08** | The system shall allow users to view the **Bags & Gear Page**. | High |
| **FR-09** | The system shall allow users to view the **Engineering Tools Page**. | High |
| **FR-10** | Users shall be able to view individual product details (Price, Name, Image). | Medium |

### 3.4 Cart & Ordering
| ID | Requirement Description | Priority |
| :--- | :--- | :--- |
| **FR-11** | The system shall allow users to **Add Items to Cart** from the product list. | High |
| **FR-12** | The system shall display a **Cart Page** listing selected items and the total price. | High |
| **FR-13** | The system shall allow users to **Place an Order**, which triggers a payment process simulation. | High |
| **FR-14** | The system shall integrate a mock **Payment Gateway** to validate transactions. | High |

### 3.5 Administration (Back Office)
| ID | Requirement Description | Priority |
| :--- | :--- | :--- |
| **FR-15** | The Admin shall be able to **Add New Products** (upload image, set price). | Medium |
| **FR-16** | The Admin shall be able to **View All Orders** placed by students. | Medium |

---

## 4. Non-Functional Requirements (NFR)
*These requirements define how the system performs.*

### 4.1 Performance
| ID | Requirement Description |
| :--- | :--- |
| **NFR-01** | The application shall load the Home Page in under **2 seconds** on standard 4G networks. |
| **NFR-02** | All UI interactions (clicks, hover effects) shall respond within **100ms**. |

### 4.2 Reliability & Availability
| ID | Requirement Description |
| :--- | :--- |
| **NFR-03** | The system shall be deployed and available online 99.9% of the time via **Vercel**. |
| **NFR-04** | The system shall handle valid routing errors (404 Page) if a user visits a non-existent link. |


---

## 5. Technology Stack
- **Frontend Framework:** React.js
- **Styling:** CSS3 (Custom Retro Theme)
- **Routing:** React Router DOM v6
- **Version Control:** Git & GitHub
- **CI/CD:** GitHub Actions (Testing) & Vercel (Deployment)