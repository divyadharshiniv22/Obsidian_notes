## 1. First, what is Pydantic?

Pydantic is a Python library that checks whether the data you receive is correct.

Imagine you are creating a registration form.

You ask a user to enter:

- Name
    
- Age
    
- Email
    

You expect:

- Name → Text
    
- Age → Number
    
- Email → Valid email address
    

But what if someone enters:

```
{
    "name": "Divya",
    "age": "hello",
    "email": "wrongemail"
}
```

This data is incorrect.

Pydantic checks the data and identifies validation errors.

Simple meaning: Pydantic is like a security checker that checks incoming data before your application uses it.

```python
from pydantic import BaseModel,ConfigDict,Field

  
  

#PostBase is a class.

#BaseModel means this class inherits Pydantic's validation features.

#title, content, and author are fields.

  

class PostBase(BaseModel):

title:str = Field(min_length=1,max_length=100) # min=1 ,max = 100

content:str = Field(min_length=1,max_length=100)

author:str = Field(min_length=1,max_length=50)

  

class PostCreate(PostBase):

#pass means do nothing.

pass

  

class PostResponse(PostBase):

model_config = ConfigDict(from_attributes=True)

  

id:int

date_posted :str

******************************************************************
## 5. Understand the complete structure

PostBase

Common fields and validation rules

- title
    
- content
    
- author
    

PostCreate

Create request

Inherits:

- title
    
- content
    
- author
    
    No additional fields
    

PostResponse

Response

Inherits:

- title
    
- content
    
- author
    
    Adds:
    
- id
    
- date_posted


```
![[Pasted image 20261112074245.png]]
