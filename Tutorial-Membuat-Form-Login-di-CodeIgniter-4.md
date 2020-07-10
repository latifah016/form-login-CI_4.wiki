# Welcome to the form-login-CI_4 wiki!
# Berikut tutorial membuat form login di CodeIgniter 4

1.  Download CodeIgniter 4 .zip/.rar di website **CodeIgniter.com/download**

2. Extrak file hasil download tadi di **xampp/htdocs/** dan rename menjadi ci_4-login. <br><br>
![](https://github.com/latifah016/form-login-CI_4/blob/master/1.%20letak%20app.PNG?raw=true)

3. Buka xampp dan jalankan apache dan mysql. <br><br>
![](https://github.com/latifah016/form-login-CI_4/blob/master/xampp%20jalan.PNG?raw=true)

4. Buka cmd, pastikan letak cmd di folder ci_4-login dan jalankan ci_4-login dengan mengetika code berikut dan enter,  `php spark serve` <br><br>
![](https://github.com/latifah016/form-login-CI_4/blob/master/jalankan%20CI-4.PNG)

5. Buka browser ketikan url [ci_4-login](http://localhost:8080/) <br><br>
![](https://github.com/latifah016/form-login-CI_4/blob/master/home%20tampilan%20awal.PNG)

6. Buat database praktikum dan buat tabel user seperti di bawah ini: <br> <br>
![](https://github.com/latifah016/form-login-CI_4/blob/master/database%20tabel%20user.PNG)

7. Buka folder **ci_4-login menggunakan sublimetext**


8. Setting database ci_4-login di **app/Config/database.php** ketikan code seperti berikut: <br><br>
![](https://github.com/latifah016/form-login-CI_4/blob/master/setting%20database.PNG)

9. Buat Controllers untuk menampikan user_form /form-login di **app/Controllers/login.php** ketikan code seperti berikut: <br> <br> 
![](https://github.com/latifah016/form-login-CI_4/blob/master/controllers%20login.PNG)

10. Buat view untuk membuat tampilan user_form /form-login di **app/Views/user_form.php** ketikan code seperti berikut: <br> <br>
![](https://github.com/latifah016/form-login-CI_4/blob/master/view%20user_form-login.PNG)

11. Buat Controllers untuk menampikan usr_view **(tampilan setelah login berhasil)** di **app/Controllers/usr.php** ketikan code seperti berikut: <br> <br> 
![](https://github.com/latifah016/form-login-CI_4/blob/master/controllers%20usr%20%7Btampilan%20login%20berhasil%7D.PNG)

12. Buat view untuk membuat tampilan usr_view **(tampilan setelah login berhasil)** di **app/Views/usr_view.php** ketikan code seperti berikut: <br> <br>
![](https://github.com/latifah016/form-login-CI_4/blob/master/views%20usr%20%7Btampilan%20login%20berhasil%7D.PNG)

13. Tampilan runing Login: [login](https:localhost:8080/login/) <br><br>
![](https://github.com/latifah016/form-login-CI_4/blob/master/tampilan%20login%20awal.PNG)

14. Tampilan runing **Login dengan User dan Password Salah **: [login Salah](https:localhost:8080/login/) <br><br>
* ![](https://github.com/latifah016/form-login-CI_4/blob/master/login%20user%26pass%20salah.PNG) <br><br>
* ![alert warning login](https://github.com/latifah016/form-login-CI_4/blob/master/alert%20login.PNG)

15. Tampilan runing **Login dengan User dan Password Benar **: [login Berhasil](https:localhost:8080/login/) <br><br>
* ![](https://github.com/latifah016/form-login-CI_4/blob/master/login%20benar.PNG) <br><br>
* ![Login Berhasil dan membuka tampilan urs_view.php](https://github.com/latifah016/form-login-CI_4/blob/master/tapilan%20login%20berhasil.PNG) 

16. Tampilan runing **ketika menekan tombol logout** : [logout Berhasil](https:localhost:8080/login/) <br><br>
* ![logout](https://github.com/latifah016/form-login-CI_4/blob/master/logout.png)  <br><br>
* ![logout sukses](https://github.com/latifah016/form-login-CI_4/blob/master/tampilan%20login%20awal.PNG)

_### 17. Selesai, See You Next Time.... _

 
