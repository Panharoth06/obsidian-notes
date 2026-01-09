
# Project Structure Example

```txt
common/
├── base_responses.py
├── exceptions.py
├── __init__.py
└── schemas.py
core
├── config.py
├── database.py
└── __init__.py
features/
├── orders
│   ├── crud.py
│   ├── __init__.py
│   ├── models.py
│   ├── routes.py
│   ├── schemas.py
│   └── services.py
├── products
│   ├── crud.py
│   ├── __init__.py
│   ├── models.py
│   ├── routes.py
│   ├── schemas.py
│   └── services.py
└── users
    ├── crud.py
    ├── __init__.py
    ├── models.py
    ├── routes.py
    ├── schemas.py
    └── services.py
main.py
.env
requirements.txt
```


> [!important] 
>## Common

### base_api_responses.py

```python
# common/base_responses.py
from typing import Any, Optional
from fastapi.responses import JSONResponse
from fastapi import Request
from datetime import datetime, timezone

class BaseAPIResponse:
	"""
	A utility class for creating consistent API responses.
	Includes timestamp and request path for better tracking.
	"""

	@staticmethod
	def success(request: Request, data: Optional[Any] = None, message: str = "Request successful", code: int = 200) -> JSONResponse:
		"""
		Returns a standardized success response.
		"""
		return JSONResponse(
			status_code=code,
			content={
				"success": True,
				"message": message,
				"data": data or {},
				"path": str(request.url.path),
				"timestamp": datetime.now(timezone.utc).isoformat()
			}
		)

	@staticmethod
	def error(code: int, request: Request, message: str = "An error occurred", data: Optional[Any] = None) -> JSONResponse:
		"""
		Returns a standardized error response.
		"""
		return JSONResponse(
			status_code=code,
			content={
				"success": False,
				"message": message,
				"data": data or {},
				"path": str(request.url.path),
				"timestamp": datetime.now(timezone.utc).isoformat()
			}
		)
```

---

### exceptions.py

```python
# common/exceptions.py
from fastapi import Request
from fastapi.responses import JSONResponse
from .base_responses import BaseAPIResponse

class APIException(Exception):
    """
    Base class for custom API exceptions.
    """
    def __init__(self, message: str, status_code: int = 400, data=None):
        self.message = message
        self.status_code = status_code
        self.data = data
    
    async def api_exception_handler(request: Request, exc: APIException):
        """
        Handles all custom APIExceptions using BaseAPIResponse.error
        """
        return BaseAPIResponse.error(
            request=request,
            message=exc.message,
            code=exc.status_code,
            data=exc.data,
        )
    
    async def generic_exception_handler(request: Request, exc: Exception):
        """
        Handles all uncaught (unexpected) exceptions in a consistent format.
        """
        return BaseAPIResponse.error(
            request=request,
            message="Internal server error",
            code=500,
            data={"detail": str(exc)},
        )
```

---

### schemas.py

```python
# common/schemas.py
from pydantic import BaseModel
from typing import Any, Generic, TypeVar, Optional
from datetime import datetime
from pydantic.generics import GenericModel

T = TypeVar("T")

class BaseAPIResponseModel(GenericModel, Generic[T]):
    error_code: int
    success: bool
    message: str
    data: Optional[T]
    path: str
    timestamp: datetime
```


---

> [!important] 
>## Core>

### config.py

```python
# core/cofig.py

import os
from dotenv import load_dotenv

# Load the .env file
load_dotenv()

# Read environment variables
DATABASE_TYPE = os.getenv('DATABASE_TYPE')
DATABASE_HOST = os.getenv('DATABASE_HOST')
DATABASE_PORT = os.getenv('DATABASE_PORT')
DATABASE_USER = os.getenv('DATABASE_USER')
DATABASE_PASSWORD = os.getenv('DATABASE_PASSWORD')
DATABASE_NAME = os.getenv('DATABASE_NAME')

# Construct the full database URL
DATABASE_URL = f"{DATABASE_TYPE}://{DATABASE_USER}:{DATABASE_PASSWORD}@{DATABASE_HOST}:{DATABASE_PORT}/{DATABASE_NAME}"
```

---

### database.py

```python
# core/database.py

from sqlalchemy.orm import sessionmaker, declarative_base
from sqlalchemy import create_engine
from .config import DATABASE_URL

engine = create_engine(DATABASE_URL)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```




> [!important] 
>## Main

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI
from features.products.routes import router as product_router
from common.exceptions import APIException, generic_exception_handler, api_exception_handler

# 1. Import database engine and Base
from core.database import engine, Base

# 2. Import models so Base knows about them
# (Even if router imports them indirectly, it's safer to be explicit here)
from features.products import models

# 3. Define the startup logic
@asynccontextmanager
async def lifespan(app: FastAPI):
    # This runs when the app starts
    print("Creating tables...")
    Base.metadata.create_all(bind=engine)
    yield
    # (Optional) Code here runs when app shuts down

app = FastAPI(title="FastAPI Product Management", 
    description="A feature-based FastAPI project example", 
    version="1.0.0",
    lifespan=lifespan # 4. Attach the logic to the app
)

# Include feature routers
app.include_router(product_router, prefix="/products", tags=["Products"])

# Register custom exception handlers
app.add_exception_handler(APIException, api_exception_handler)
app.add_exception_handler(Exception, generic_exception_handler)

@app.get("/")
def home():
    return {"message": "Welcome to FastAPI Product Management!"}
```