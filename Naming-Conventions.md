## API Naming & Architecture Directory

| Action Focus | HTTP Verb | API URI Path | Controller Method | Action Class & Method | Policy Method | Laratrust Permission |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **List Data** | `GET` | `/get/.../user/index` | `index` | `UserActions -> index()` | `viewAny` | `readAny-users` |
| **Single Record** | `GET` | `/get/.../user/view/{id}` | `show` | `UserActions -> show()` | `view` | `read-users` |
| **Save New** | `POST` | `/post/.../user/create` | `store` | `UserActions -> store()` | `create` | `create-users` |
| **Save Changes** | `PATCH` | `/post/.../user/update/{id}` | `update` | `UserActions -> update()` | `update` | `update-users` |
| **Delete** | `DELETE` | `/post/.../user/delete/{id}` | `destroy` | `UserActions -> destroy()` | `delete` | `delete-users` |
| **Restore Deleted** | `POST` | `/post/.../user/restore/{id}` | `restore` | `UserActions -> restore()` | `restore` | `restore-users` |
| **Approve New** | `POST` | `/post/.../user/authorize-create/{id}` | `authorizeCreate` | `UserActions -> authorizeCreate()` | `authorizeCreate` | `authorizeCreate-users` |
| **Approve Changes** | `POST` | `/post/.../user/authorize-update/{id}` | `authorizeUpdate` | `UserActions -> authorizeUpdate()` | `authorizeUpdate` | `authorizeUpdate-users` |
| **Approve Delete** | `POST` | `/post/.../user/authorize-delete/{id}` | `authorizeDelete` | `UserActions -> authorizeDelete()` | `authorizeDelete` | `authorizeDelete-users` |
| **Approve Restore** | `POST` | `/post/.../user/authorize-restore/{id}` | `authorizeRestore` | `UserActions -> authorizeRestore()` | `authorizeRestore` | `authorizeRestore-users` |