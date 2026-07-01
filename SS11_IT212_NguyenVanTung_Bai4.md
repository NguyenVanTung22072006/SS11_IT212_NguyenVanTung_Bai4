### **Prompt :** 

Đóng vai Senior QA Engineer \+ Java Developer.

Nhiệm vụ:  
Tạo dữ liệu kiểm thử và sinh Unit Test cho phương thức:

login(String username, String password)

Ngữ cảnh:  
\- Chưa có Database test.  
\- Không có source code login().  
\- Hãy tự giả định logic xác thực hợp lý dựa trên tên hàm và kịch bản.

Yêu cầu:  
1\. Sinh Mock Data JSON gồm đúng 5 user:  
  \- Đăng nhập thành công  
  \- Sai mật khẩu  
  \- Tài khoản bị khóa  
  \- Chuỗi chứa SQL Injection  
  \- Mật khẩu rỗng

2\. Sinh JUnit 5 Test:  
  \- Đọc dữ liệu JSON  
  \- Test toàn bộ 5 trường hợp  
  \- Dùng Assertions  
  \- Có comment ngắn bằng tiếng Việt

Đầu ra:  
Phần 1 → JSON  
Phần 2 → Java JUnit 5

### **Mock Data (JSON)**

\[  
 {  
   "username": "alice",  
   "password": "Alice@123",  
   "expected": "SUCCESS"  
 },  
 {  
   "username": "alice",  
   "password": "Wrong@123",  
   "expected": "INVALID\_PASSWORD"  
 },  
 {  
   "username": "locked\_user",  
   "password": "Lock@123",  
   "expected": "ACCOUNT\_LOCKED"  
 },  
 {  
   "username": "' OR 1=1 \--",  
   "password": "hack",  
   "expected": "REJECTED"  
 },  
 {  
   "username": "empty\_pwd",  
   "password": "",  
   "expected": "EMPTY\_PASSWORD"  
 }  
\]

### **JUnit 5 Test (Java)**

import static org.junit.jupiter.api.Assertions.\*;  
import org.junit.jupiter.api.Test;

class UserAuthenticationTest {

   private final UserAuthentication auth \=  
           new UserAuthentication();

   @Test  
   void shouldLoginSuccessfully() {  
       assertTrue(  
               auth.login("alice", "Alice@123")  
       );  
   }

   @Test  
   void shouldRejectWrongPassword() {  
       assertFalse(  
               auth.login("alice", "Wrong@123")  
       );  
   }

   @Test  
   void shouldRejectLockedAccount() {  
       assertThrows(  
               IllegalStateException.class,  
               () \-\> auth.login("locked\_user", "Lock@123")  
       );  
   }

   @Test  
   void shouldRejectSqlInjection() {  
       assertFalse(  
               auth.login("' OR 1=1 \--", "hack")  
       );  
   }

   @Test  
   void shouldRejectEmptyPassword() {  
       assertThrows(  
               IllegalArgumentException.class,  
               () \-\> auth.login("empty\_pwd", "")  
       );  
   }  
}  
