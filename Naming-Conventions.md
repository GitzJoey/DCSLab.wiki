## API Naming & Architecture Directory

| Action Focus | HTTP Verb | API URI Path | Controller Method | Policy Method | Laratrust Permission |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **List Data** | `GET` | `/get/.../user/index` | `index` | `viewAny` | `readAny-users` |
| **Single Record** | `GET` | `/get/.../user/view/{id}` | `show` | `view` | `read-users` |
| **Save New** | `POST` | `/post/.../user/create` | `store` | `create` | `create-users` |
| **Save Changes** | `PATCH` | `/post/.../user/update/{id}` | `update` | `update` | `update-users` |
| **Delete** | `DELETE` | `/post/.../user/delete/{id}` | `destroy` | `delete` | `delete-users` |
| **Restore Deleted** | `POST` | `/post/.../user/restore/{id}` | `restore` | `restore` | `restore-users` |
| **Approve New** | `POST` | `/post/.../user/authorize-create/{id}` | `authorizeCreate` | `authorizeCreate` | `authorizeCreate-users` |
| **Approve Changes** | `POST` | `/post/.../user/authorize-update/{id}` | `authorizeUpdate` | `authorizeUpdate` | `authorizeUpdate-users` |
| **Approve Delete** | `POST` | `/post/.../user/authorize-delete/{id}` | `authorizeDelete` | `authorizeDelete` | `authorizeDelete-users` |
| **Approve Restore** | `POST` | `/post/.../user/authorize-restore/{id}` | `authorizeRestore` | `authorizeRestore` | `authorizeRestore-users` |