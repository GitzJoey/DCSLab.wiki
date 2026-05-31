## API Naming & Architecture Directory

| Action Focus | HTTP Verb | API URI Path | Controller Method | Form Request Class | API Resource Class | Policy Method | Laratrust Permission |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **List Data** | `GET` | `/get/.../user/view` | `index` | `UserIndexRequest` | `UserResource::collection` | `viewAny` | `read-users` |
| **Single Record** | `GET` | `/get/.../user/view/{id}` | `show` | *None (Route Binding)* | `UserResource` | `view` | `read-users` |
| **Save New** | `POST` | `/post/.../user/create` | `store` | `UserStoreRequest` | `UserResource` | `create` | `create-users` |
| **Save Changes** | `POST` | `/post/.../user/update/{id}` | `update` | `UserUpdateRequest` | `UserResource` | `update` | `update-users` |
| **Delete** | `POST` | `/post/.../user/delete/{id}` | `destroy` | *None (Route Binding)* | *None (Empty/204)* | `delete` | `delete-users` |