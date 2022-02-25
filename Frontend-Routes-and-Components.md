# Frontend Routes

- Root
    - App
        - `NavHeader`
            - `SearchBar`
            - `NavLinks`
            - `SubmitNewProduct` (redirects to `/login` if logged out)
            - `CurrentUser`/`LogIn`
        - [Components]
        - `Footer`

## If not logged in:

- `/`
- `/products` (redirects to `/`)
    - `ProductIndex`
        - `ProductIndexItem` (modal)
            - `Comments`
- `/login`
    - `LogInForm``
- `/signup`
    - `SignUpForm`

## If logged in, also:

- `/users/:userId`
    - `Profile Component`
    - `ProductIndex` (commented products)
        - `ProductIndexItem` (modal)
- `products/new`
    - `ProductForm`
- `products/:productId`
    - `ProductShow`
- `products/:productId/edit`
    - `ProductForm`



