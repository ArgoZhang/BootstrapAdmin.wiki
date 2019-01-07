```json
  "TokenValidateOption": {
    "Issuer": "BA",
    "Audience": "api",
    "Expires": 5,
    "SecurityKey": "BootstrapAdmin-V1.1"
  }
```  
本系统支持WebApi Bear Jwt 授权模式，Token请求地址为 [HttpPost] http://localhost:50852/api/Login 详细调用方法请查看 UnitTest api/LoginTest  
```c#
    public class LoginTest : ControllerTest
    {
        public LoginTest(BAWebHost factory) : base(factory, "api/Login") { }

        [Fact]
        public async void Login_Ok()
        {
            var resq = await Client.PostAsJsonAsync("", new { userName = "Admin", password = "123789" });
            var _token = await resq.Content.ReadAsStringAsync();
            Assert.NotNull(_token);
        }
    }
```