## Entities creation after a fresh installation

Once you have a fresh install and have already run _migrate_ command, run the following in django's shell:
```python
>>> from orders.models import *
>>> mike = Customer.objects.create(name='Mike', email='mike@mi.ke')
>>> milk = Product.objects.create(name='Milk', price=10)
>>> cheese = Product.objects.create(name='Cheese', price=8)
>>> mike.allowed_products.add(milk)
>>> mike.allowed_products.add(cheese)
```
This way you will have a customer and allowed products for you to create and order.