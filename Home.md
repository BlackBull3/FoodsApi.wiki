
# **Food Management System Documentation**  
*"From Code to Cuisine: A Modular light-wieght Full-Stack Solution"*  
**Team Name**: [Insert Team Name]  
**Version**: 2.0 (Detailed Edition)  
**Date**: [Insert Date]  

---

## **Table of Contents**  
1. [Executive Summary](#1-executive-summary)  
2. [System Architecture](#2-system-architecture)  
3. [Directory Structure](#3-directory-structure)  
4. [Core Models & Relationships](#4-core-models--relationships)  
5. [Workflows & Use Cases](#5-workflows--use-cases)  
6. [Security Implementation](#6-security-implementation)  
7. [Services, DTOs & API Endpoints](#7-services-dtos--api-endpoints)  
8. [Setup, Deployment & Testing](#8-setup-deployment--testing)  
9. [Error Handling & Logging](#9-error-handling--logging)  
10. [Future Enhancements](#10-future-enhancements)  
11. [Appendices](#11-appendices)  

---

## **1. Executive Summary**  
A modular full-stack system designed to streamline restaurant operations, featuring:  
- **Backend**: .NET Core 6 API with RBAC, JWT authentication, and PostgreSQL integration.  
- **Frontend**: Angular 15 app with role-specific UIs (Admin, Chef, Client).  
- **Auxiliary Service**: Lightweight Express.js app for email handling (password resets, verification).  

---

## **2. System Architecture**  
### **2.1 Component Interaction**  
```
┌───────────────────┐           ┌───────────────────┐           ┌───────────────────┐
│   .NET Core API   │           │   Angular 15      │           │   Express.js      │
│   (FoodsApi)      │◄─HTTP────►│   (foods-app)     │◄─Email───►│   (Email Service) │
└───────────────────┘   REST    └───────────────────┘  Triggers └───────────────────┘
```  

### **2.2 Backend Layers**  
- **Controllers**:  
  - `Admin/AuthController.cs`: Manages user registration, login, and RBAC.  
  - `Admin/LaboratoryMealsController.cs`: Handles meal CRUD operations.  
  - `Chef/OrdersController.cs`: Updates order statuses.  
- **Data Layer**:  
  - Entity Framework Core with PostgreSQL.  
  - Migrations for schema versioning (e.g., `RBACdatamodeling.cs`).  
- **Security Layer**:  
  - JWT token generation and validation.  
  - Role-based authorization using `[Authorize(Roles = "Admin")]`.  

### **2.3 Frontend Modules**  
- **Admin Module**:  
  - `/admin/meals`: Meal management UI with forms and tables.  
  - `/admin/users`: User role assignment and deletion.  
- **Chef Module**:  
  - `/chef`: Real-time order queue with status updates.  
- **Client Module**:  
  - `/client-menu`: Browse meals, place orders, and submit feedback.  

---

## **3. Directory Structure**  
### **3.1 Backend (`FoodsApi`)**  
```
FoodsApi/  
├── Controllers/  
│   ├── Admin/  
│   │   ├── AuthController.cs          // User/Role management (RegisterAdmin, DeleteUser)  
│   │   ├── LaboratoryMealsController.cs  // Meal CRUD (CreateMeal, UpdateMeal)  
│   │   └── LaboratoryIngredientsController.cs  // Ingredient CRUD (CreateIngredient)  
│   ├── Chef/  
│   │   └── OrdersController.cs        // PATCH /api/chef/orders/{id}/status  
│   └── Client/  
│       └── MenuController.cs          // GET /api/client/menu (available meals)  
├── Models/  
│   ├── User.cs                        // Properties: Id, Email, RoleId, IsVerified  
│   ├── Role.cs                        // Properties: Id, Name (Admin/Chef/Client)  
│   ├── Meal.cs                        // Properties: Id, Name, Ingredients (List<MealIngredient>)  
│   ├── MealIngredient.cs              // Properties: Id, Name  
│   └── Order.cs                       // Properties: Id, Status, MealId, CreatedAt  
├── DTOs/  
│   ├── Auth/  
│   │   ├── LoginDTO.cs                // Input: Email, Password  
│   │   └── RegisterDTO.cs             // Input: Email, Password  
│   ├── Meals/  
│   │   ├── MealCreateDTO.cs           // Input: Name, List<int> IngredientIds  
│   │   └── MealResponseDTO.cs         // Output: Id, Name, Ingredients (List<IngredientDTO>)  
│   └── Orders/  
│       └── OrderResponseDTO.cs        // Output: Id, Status, MealDetails  
└── Migrations/                        // EF Core schema snapshots (e.g., RBACdatamodeling)  
```  

### **3.2 Frontend (`foods-app`)**  
```
foods-app/  
├── src/app/  
│   ├── admin/  
│   │   ├── ingredients/  
│   │   │   ├── ingredients.component.ts  // Fetches ingredients via IngredientService  
│   │   │   └── ingredient-form.component.ts  // Form for Create/Edit  
│   │   ├── meals/  
│   │   │   ├── meals.component.ts        // Lists all meals  
│   │   │   └── meal-form.component.ts    // Form for meal creation  
│   │   └── users/  
│   │       └── users.component.ts        // Lists users, triggers UserService.deleteUser()  
│   ├── chef/  
│   │   └── chef-profile.component.ts     // Fetches orders via ChefService  
│   ├── client/  
│   │   └── client-menu.component.ts      // Submits orders via ClientService  
│   ├── components/  
│   │   ├── login/                        // Login form (AuthService.login())  
│   │   └── forgot-password/              // Triggers AuthService.forgotPassword()  
│   ├── guards/  
│   │   ├── auth.guard.ts                 // Blocks unauthenticated users  
│   │   └── role.guard.ts                 // Restricts routes by role  
│   └── services/  
│       ├── auth.service.ts               // Handles JWT token validation  
│       └── meal.service.ts               // CRUD operations for meals  
└── public/  
    └── favicon.ico                       // App icon  
```  

---

## **4. Core Models & Relationships**  
### **4.1 Database Schema (ER Diagram)**  
```
User (1) ────────┐  
                 ├── UserRole (Join Table)  
Role (1) ────────┘  

Meal (1) ────────┐  
                 ├── MealIngredient (Join Table)  
Ingredient (1) ──┘  

Order (N) ──────► Meal (1)  
```  

### **4.2 Model Relationships**  
- **User ↔ Role**: Many-to-Many (via `UserRole` join table).  
- **Meal ↔ Ingredient**: Many-to-Many (via `MealIngredient` join table).  
- **Order → Meal**: One-to-Many (one meal can have multiple orders).  

---

## **5. Workflows & Use Cases**  
### **5.1 Admin Creates a Meal**  
1. **UI**: Admin navigates to `/admin/meals/create`.  
2. **Form Submission**:  
   - Angular `MealFormComponent` collects `MealCreateDTO` (name + ingredient IDs).  
   - Calls `MealService.createMeal(dto)`.  
3. **API Call**:  
   - `POST /api/admin/laboratory/meals` → `LaboratoryMealsController.CreateMeal()`.  
   - Backend validates ingredients, saves to DB via EF Core.  
4. **Response**:  
   - Returns `201 Created` with `MealResponseDTO`.  

### **5.2 Chef Updates Order Status**  
1. **UI**: Chef selects an order from `/chef` queue.  
2. **Status Change**:  
   - `ChefService.updateOrderStatus(orderId, "Completed")`.  
3. **API Call**:  
   - `PATCH /api/chef/orders/{orderId}/status` → `OrdersController.UpdateStatus()`.  
4. **Backend Logic**:  
   - Updates `Order.Status` and triggers notification (future enhancement).  

### **5.3 Client Submits Feedback**  
1. **UI**: Client navigates to `/client-menu/feedback`.  
2. **Form Submission**:  
   - `FeedbackCreateDTO` (message) sent via `ClientService.submitFeedback()`.  
3. **API Call**:  
   - `POST /api/client/menu/feedback` → `MenuController.SubmitFeedback()`.  
4. **Backend Logic**:  
   - Saves feedback to `Feedbacks` table.  

---

## **6. Security Implementation**  
### **6.1 JWT Authentication Flow**  
1. **Login**:  
   - User submits credentials → `AuthService.login()` → `POST /api/admin/auth/login`.  
   - Backend validates credentials → returns JWT with `ClaimTypes.Role`.  
2. **Token Storage**:  
   - Angular stores JWT in `localStorage`.  
3. **Token Validation**:  
   - `AuthInterceptor` injects token into headers for all HTTP requests.  
   - `AuthGuard` and `RoleGuard` validate token and role claims before routing.  

### **6.2 Role-Based Access Control (RBAC)**  
- **Admin**:  
  - Access: `/admin/*`, `DELETE /api/admin/auth/users/{email}`.  
- **Chef**:  
  - Access: `/chef`, `PATCH /api/chef/orders/{id}/status`.  
- **Client**:  
  - Access: `/client-menu`, `POST /api/client/menu/feedback`.  

---

## **7. Services, DTOs & API Endpoints**  
### **7.1 Key Services**  
| **Service**       | **Key Methods**                                   |  
|--------------------|---------------------------------------------------|  
| `UserService`      | `registerAdmin()`, `deleteUser()`, `getUsers()`   |  
| `MealService`      | `getMeals()`, `createMeal()`, `deleteMeal()`      |  
| `AuthService`      | `login()`, `validateToken()`, `resetPassword()`   |  

### **7.2 Critical API Endpoints**  
| **Endpoint**                              | **Method** | **Description**                          |  
|-------------------------------------------|------------|------------------------------------------|  
| `/api/admin/auth/register-admin`          | POST       | Register a new admin user                |  
| `/api/admin/laboratory/meals`             | POST       | Create a meal                            |  
| `/api/chef/orders/{id}/status`            | PATCH      | Update order status (e.g., "Completed")  |  
| `/api/client/menu/feedback`               | POST       | Submit feedback                          |  

---

## **8. Setup, Deployment & Testing**  
### **8.1 Backend Setup**  
1. **Prerequisites**:  
   - .NET 9 SDK  
   - SQL SERVER (update `appsettings.json` connection string).  
2. **Database Migration**:  
   ```bash  
   dotnet ef database update --context RestaurantContext  
   ```  
3. **Run**:  
   ```bash  
   dotnet run --project FoodsApi  
   ```  

### **8.2 Frontend Setup**  
1. **Install Dependencies**:  
   ```bash  
   cd foods-app && npm install  
   ```  
2. **Run**:  
   ```bash  
   ng serve --port 4200  
   ```  

### **8.3 Email Service Setup**  
1. **Install MailHog**:  
   ```bash  
   brew install mailhog  
   mailhog  
   ```  
2. **Run Express.js**:  
   ```bash  
   cd mailhog-express-app && node app.js  
   ```  

---

## **9. Error Handling & Logging**  
### **9.1 Global Exception Handling (Backend)**  
- **Middleware**: Custom middleware in `Program.cs` catches exceptions and returns standardized error responses.  
- **Example**:  
  ```csharp  
  app.UseExceptionHandler(errorApp => {  
      errorApp.Run(async context => {  
          context.Response.StatusCode = 500;  
          await context.Response.WriteAsync("An unexpected error occurred.");  
      });  
  });  
  ```  

### **9.2 Frontend Error Handling**  
- **HTTP Interceptor**: `auth.interceptor.ts` catches 401/403 errors and redirects to login.  
- **Service-Level Handling**:  
  ```typescript  
  // meal.service.ts  
  deleteMeal(id: number): Observable<void> {  
    return this.http.delete<void>(`${this.apiUrl}/${id}`).pipe(  
      catchError(error => {  
        console.error("Delete failed:", error);  
        return throwError(() => error);  
      })  
    );  
  }  
  ```  

---

## **10. Future Enhancements :) **  
1. **Real-Time Notifications**:  
   - Integrate SignalR for live order updates to chefs.  
2. **Logging**:  
   - Implement Serilog for structured logging in .NET Core.  
3. **Dockerization**:  
   - Create Dockerfiles for backend, frontend, and email service.  
4. **UI/UX Improvements**:  
   - Add loading spinners and success/error toasts.  

---

## **11. Appendices**  
### **A. Full Directory Structure**  
See attached `lstree.txt` for the complete file hierarchy.  

### **B. Glossary**  
- **DTO**: Data Transfer Object (ensures data integrity between layers).  
- **RBAC**: Role-Based Access Control.  
- **JWT**: JSON Web Token (secure stateless authentication).  

--- 
