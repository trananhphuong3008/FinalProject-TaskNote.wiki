
- [Actor-System](#Actor-System)
- [Usecase](#Use-case-diagram)
- [Class-Diagram](#Class-Diagram)
- [ERD](#ERD)



## Actor-System
### Tên bảng 
| STT | Tên | Ý Nghĩa|
|---|---|---|
| 1 | Post | Là bài viết được tạo bởi thành viên  |
| 2 | Thành viên | Là các thành viên bình thường của hệ thống có quyền chỉnh sửa , thêm , xóa task list |

### Danh Sách các UseCase
| STT | Tên | Mô Tả|
|---|---|---|
| 1 | Login | Người dùng đăng nhập vào hệ thống task list  |
| 2 | Signin | Người dùng có thể đăng kí tài khoản để sử dụng  |
| 3 | Member | Có thể làm đủ chức năng trong hệ thống  |
| 4 | Tạo task List | Member có thể thêm task list mới  |
| 5 | Sửa task list | Member có thể sửa task list mới  |
| 6 | Xóa task list | Member có thể xóa task list mới  |
| 7 | Search tên task | Member có thể tìm kiếm task đã thêm  |


## Use-case-diagram
 ![image](https://user-images.githubusercontent.com/75055731/161105683-31d60d1c-25cd-4590-9435-9bfc1396c70b.png)
-                                    Figure 1. Use case diagram of task notes website

Our use case diagram describes the flow of the task note  website running, forcing users to log in to use.
When a user logins to a website, they can view, add, edit and delete , search tasks . Task  note  with display in a popup. Functions include edit and create will be verified input, and when the user prefers to delete the task, it will show a popup warning.
In case the user does not have an account, they must register to log in to the account to display the login view

## Class-Diagram
We have two tables: Members and Task

Task has : **Title**, Description, Status, URL

Task  has 2 functions that are View Task, Important.

Members : **id**, username, password.

Members can login, signup, add, delete Task , update Task

Requirement: Each Task  could be uploaded by one and only one member, and a member can upload zero or many Tasks.

  ![image](https://user-images.githubusercontent.com/75055731/161108752-c7857731-c366-4df8-89bb-db4adeafb507.png)
-                                             Figure 2. Use case diagram of task notes website


## ERD
+ Member(**Username**, password)

+ Task(**Title**,description, URL, Status)

  ![image](https://user-images.githubusercontent.com/75055731/161109141-dcfb025a-c68c-4c81-be9a-2286f467d166.png)
-                                            Figure 3. ERD of task notes website




# Analyze


