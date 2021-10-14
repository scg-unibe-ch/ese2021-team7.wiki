A very crude overview over the system architecture as reference. This can be expanded. Because one cannot add pictures here, I try to do this with text only.
**View in edit mode**

|________________________________________|     ------>|Category         |\n
|   Post                                 |     |      |_________________|
|________________________________________|     |      |categories: Enum |
|Id: int                                 |     |      |_________________|
|Title: string                           |     |
|Text:string                             |     |
|Image: string                           |     |
|Upvote: int                             |     |
|Downvote: int                           |     |
|Score: int                              |     |
|Category: int                           |-----|
|CreationDate: date                      |           _____________________________
|CreationUser: User                      |--------->|User                         |
|________________________________________|          |_____________________________|
|create(Post):Promise<Post>              |          |id: int                      |
|getById(id):Promise<Post>               |          |Username: string             |
|upvote(id):Promise<Post>                |          |Password: string             |
|downvote(id):Promise<Post>              |          |Birthday: date               |
|changeCategory(id):Promise<Post>        |          |Address: string              |
|changeTitleTextOrImage(id):Promise<Post>|          |Housenumber: string          |
|getByUser(User,sortBy):Promise<Post>    |          |City: string                 |
|getAll(sortBy):Promise<Post>            |          |Zipcode: string              |
|________________________________________|          |Firstname: string            |
                                                    |Lastname: string             |
                                                    |isAdmin: bool                |
                                                    |_____________________________|
                                                    |register(User):Promise<User> |
                                                    |login(User):Promise<User>    |
                                                    |_____________________________|