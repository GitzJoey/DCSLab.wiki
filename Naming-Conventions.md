## API Naming & Architecture Directory

| Action Focus | HTTP Verb | API URI Path | Controller Method | Policy Method | Action Class & Method | Laratrust Permission |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **List Data** | `GET` | `/get/.../user/index` | `index` | `viewAny` | `UserActions -> readAny()` | `readAny-users` |
| **Single Record** | `GET` | `/get/.../user/view/{id}` | `show` | `view` | `UserActions -> read()` | `read-users` |
| **Save New** | `POST` | `/post/.../user/create` | `store` | `create` | `UserActions -> create()` | `create-users` |
| **Save Changes** | `PATCH` | `/post/.../user/update/{id}` | `update` | `update` | `UserActions -> update()` | `update-users` |
| **Delete** | `DELETE` | `/post/.../user/delete/{id}` | `destroy` | `delete` | `UserActions -> delete()` | `delete-users` |
| **Restore Deleted** | `POST` | `/post/.../user/restore/{id}` | `restore` | `restore` | `UserActions -> restore()` | `restore-users` |
| **Approve New** | `POST` | `/post/.../user/authorize-create/{id}` | `authorizeCreate` | `authorizeCreate` | `UserActions -> authorizeCreate()` | `authorizeCreate-users` |
| **Approve Changes** | `POST` | `/post/.../user/authorize-update/{id}` | `authorizeUpdate` | `authorizeUpdate` | `UserActions -> authorizeUpdate()` | `update-users` |
| **Approve Delete** | `POST` | `/post/.../user/authorize-delete/{id}` | `authorizeDelete` | `authorizeDelete` | `UserActions -> authorizeDelete()` | `authorizeDelete-users` |
| **Approve Restore** | `POST` | `/post/.../user/authorize-restore/{id}` | `authorizeRestore` | `authorizeRestore` | `UserActions -> authorizeRestore()` | `authorizeRestore-users` |