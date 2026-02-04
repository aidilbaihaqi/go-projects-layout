# delivery

🌐 **[Read in English](README.md)**

Folder ini berisi transport/presentation layer. Menangani HTTP requests dan responses.

## Struktur

```
delivery/
└── http/
    ├── handler/
    │   └── user_handler.go    # HTTP handlers
    ├── routes/
    │   └── routes.go          # Route registration
    ├── request/
    │   └── user_request.go    # Request DTOs
    └── response/
        └── response.go        # Response utilities
```

## Files

### handler/user_handler.go

HTTP handlers yang menghubungkan HTTP request dengan usecase:

```go
type UserHandler struct {
    createUserUC *user.CreateUserUsecase
    getUserUC    *user.GetUserUsecase
    // ...
}

func (h *UserHandler) Create(c *gin.Context) {
    var req request.CreateUserRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        response.BadRequest(c, err.Error())
        return
    }
    
    result, err := h.createUserUC.Execute(input)
    // Handle response
}
```

### routes/routes.go

Register endpoints:

```go
func RegisterUserRoutes(r *gin.Engine, h *handler.UserHandler, jwtSecret string) {
    v1 := r.Group("/api/v1")
    
    users := v1.Group("/users")
    users.Use(middleware.Auth(jwtSecret))
    {
        users.POST("", h.Create)
        users.GET("", h.List)
        users.GET("/:id", h.Get)
        users.PUT("/:id", h.Update)
        users.DELETE("/:id", h.Delete)
    }
}
```

### request/user_request.go

Request DTOs dengan validation tags:

```go
type CreateUserRequest struct {
    Email    string `json:"email" binding:"required,email"`
    Password string `json:"password" binding:"required,min=8"`
    Name     string `json:"name" binding:"required,min=2"`
}
```

### response/response.go

Standard response format:

```go
type Response struct {
    Success bool        `json:"success"`
    Data    interface{} `json:"data,omitempty"`
    Error   *ErrorInfo  `json:"error,omitempty"`
    Meta    *Meta       `json:"meta,omitempty"`
}

func Success(c *gin.Context, data interface{})
func Error(c *gin.Context, code int, message string)
func NotFound(c *gin.Context, message string)
```

## Menambah Handler Baru

1. Buat `handler/product_handler.go`
2. Buat `request/product_request.go`
3. Register di `routes/routes.go`

## Best Practices

- ✅ Validate request di handler
- ✅ Map request ke usecase input
- ✅ Handle errors dengan switch/case
- ✅ Use consistent response format
- ❌ Jangan business logic di handler
- ❌ Jangan akses repository dari handler
