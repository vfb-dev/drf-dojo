# DRF Dojo

Welcome to my personal **DRF Dojo**!
This repository contains hands-on experiments that helped me learn how to build REST APIs with **Django REST Framework (DRF)**.

## What I’ve Learned

### **REST API Fundamentals**

* **Function-Based Views** – Handling student requests with `@api_view`.
* **CRUD Operations** – Creating, reading, updating, and deleting student records.
* **HTTP Status Codes** – Returning `201 Created` for a new student and `404 Not Found` when a student doesn’t exist.

### **Views & Routing**

* **Class-Based Views** – Writing separate methods for each HTTP verb with `APIView`.
* **Mixins & Generic Views** – Reusing common actions to build list and detail endpoints.
* **ViewSets & Routers** – Pairing `ModelViewSet` with `DefaultRouter` to generate employee routes under `/api/v1/employees/`.

### **Serializers & Relationships**

* **Model Serializers** – Turning Django model instances into response data and validating incoming requests.
* **Foreign Keys** – Linking blog posts to authors and comments to posts.
* **Nested Serializers** – Including each post’s comments in the same API response.

### **Filtering, Search & Pagination**

* **Custom Filters** – Finding employees by name, job title, or a range of employee IDs.
* **Search & Ordering** – Searching blog titles and content with `q` and sorting results with `order-by`.
* **Pagination** – Using `limit` and `offset` for blog posts and `page_num` and `page_size` for employees.

### **Authentication & Permissions**

* **User Registration** – Checking that passwords match and the email address is available.
* **JWT Authentication** – Issuing access and refresh tokens at registration and renewing access tokens.
* **Object-Level Permissions** – Allowing only the author to edit or delete a blog post.

## Project Structure

```bash
drf-dojo/
├── api/
│   ├── filters.py        # Employee filters
│   ├── paginations.py    # Custom employee pagination
│   ├── permissions.py    # Admin and author permissions
│   ├── serializers.py    # Students, employees, and registration
│   ├── urls.py           # API routes and router
│   └── views.py          # API views and viewsets
├── blogs/                # Blog and comment models and serializers
├── drf_lab/              # Django settings and root URLs
├── employees/            # Employee model and migrations
├── students/             # Student model and basic Django view
├── user/                 # Starter Django app
├── manage.py             # Django management commands
└── README.md             # You are here!
```

## Author

vfb-dev — Turning ideas into web apps
