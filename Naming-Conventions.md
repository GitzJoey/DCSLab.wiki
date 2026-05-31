## API Naming & Architecture Directory

| Action Focus | HTTP Verb | API URI Path | Controller Method | Policy Method | Laratrust Permission |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **List Data** | `GET` | `/get/.../user/view` | `index` | `viewAny` | `readAny-users` |
| **Single Record** | `GET` | `/get/.../user/view/{id}` | `show` | `view` | `read-users` |
| **Save New** | `POST` | `/post/.../user/create` | `store` | `create` | `create-users` |
| **Save Changes** | `PATCH` | `/post/.../user/update/{id}` | `update` | `update` | `update-users` |
| **Delete** | `DELETE` | `/post/.../user/delete/{id}` | `destroy` | `delete` | `delete-users` |