Welcome to the coffee-shop-demo wiki!

## Database definition

### User
```
{
   id: string;
   name: string;
   avatar: string;
   idByOA?: string;
}
```

### Category
```
{
   id: string;
   name: string;
   icon: string; // icon url
}
```

### Product
```
{
    id: string;
    name: string;
    price: number;
    image: string;
    description: string;
    categoryId: string[];
    variants: Array;
}
```
### Store
```
{
    id: number;
    name: string;
    address: string;
    lat: number;
    long: number;
}
```
