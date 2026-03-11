<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ha Giang Travel</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Poppins;
scroll-behavior:smooth;
}

body{
background:#f5f5f5;
}

/* NAVBAR */

nav{
background:#0f5132;
color:white;
display:flex;
justify-content:space-between;
align-items:center;
padding:15 px 10 %;
position:sticky;
top:0;
z-index:1000;
}

nav ul{
display:flex;
list-style:none;
}

nav ul li{
margin-left:25 px;
}

nav a{
color:white;
text-decoration:none;
}

/* HERO */

.hero{
height:100 vh;
background:url("https://images.unsplash.com/photo-1544735716-392fe2489ffa") center/cover no-repeat;
display:flex;
justify-content:center;
align-items:center;
text-align:center;
color:white;
}

.hero h1{
font-size:60 px;
background:r g b a (0,0,0,0.5);
padding:20 px 40 px;
border-radius:10 px;
}

/* SECTION */

section{
padding:80 px 10 %;
}

section h2{
text-align:center;
margin-bottom:40 px;
color:#0f5132;
}

/* GRID */

.grid{
display:grid;
grid-template-columns:repeat (auto-fit,minmax (250 px,1 fr));
gap:25 px;
}

.card{
background:white;
border-radius:10 px;
overflow:hidden;
box-shadow:0 4 px 12 px r g b a (0,0,0,0.2);
transition:0.3s;
}

.card:hover{
transform:translateY(-10px);
}

.card img{
width:100%;
height:200px;
object-fit:cover;
}

.card h3{
padding:15px;
}

/* TOUR TABLE */

table{
width:100%;
border-collapse:collapse;
background:white;
}

th,td{
padding:15px;
border:1px solid #ddd;
text-align:center;
}

th{
background:#0f5132;
color:white;
}

/* GALLERY */

.gallery{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
gap:15px;
}

.gallery img{
width:100%;
height:200px;
object-fit:cover;
border-radius:8px;
}

/* FORM */

form{
max-width:500px;
margin:auto;
display:flex;
flex-direction:column;
}

input,textarea{
margin:10px 0;
padding:10px;
}

button{
background:#0f5132;
color:white;
padding:12px;
border:none;
cursor:pointer;
}

/* FOOTER */

footer{
background:#222;
color:white;
text-align:center;
padding:20px;
}

</style>
</head>

<body>

<nav>

<h2>Ha Giang Travel</h2>

<ul>
<li><a href="#home">Trang chủ</a></li>
<li><a href="#places">Địa điểm</a></li>
<li><a href="#food">Ẩm thực</a></li>
<li><a href="#tour">Tour</a></li>
<li><a href="#gallery">Ảnh</a></li>
<li><a href="#contact">Liên hệ</a></li>
</ul>

</nav>

<!-- HERO -->

<div class="hero" id="home">
<h1>Khám Phá Hà Giang Hùng Vĩ</h1>
</div>

<!-- PLACES -->

<section id="places">

<h2>Địa điểm nổi bật</h2>

<div class="grid">

<div class="card">
<img src="https://upload.wikimedia.org/wikipedia/commons/9/90/Ha_Giang_Loop.jpg">
<h3>Đèo Mã Pí Lèng</h3>
</div>

<div class="card">
<img src="https://upload.wikimedia.org/wikipedia/commons/e/e7/Lung_Cu_Flag_Tower.jpg">
<h3>Cột cờ Lũng Cú</h3>
</div>

<div class="card">
<img src="https://upload.wikimedia.org/wikipedia/commons/2/2e/Dong_Van_Karst_Plateau.jpg">
<h3>Cao nguyên đá Đồng Văn</h3>
</div>

</div>

</section>

<!-- FOOD -->

<section id="food">

<h2>Ẩm thực Hà Giang</h2>

<div class="grid">

<div class="card">
<img src="https://upload.wikimedia.org/wikipedia/commons/8/8c/Thang_co.jpg">
<h3>Thắng Cố</h3>
</div>

<div class="card">
<img src="https://upload.wikimedia.org/wikipedia/commons/0/05/Chao_au_tau.jpg">
<h3>Cháo Ấu Tẩu</h3>
</div>

<div class="card">
<img src="https://upload.wikimedia.org/wikipedia/commons/b/b4/Tam_giac_mach_cake.jpg">
<h3>Bánh Tam Giác Mạch</h3>
</div>

</div>

</section>

<!-- TOUR PRICE -->

<section id="tour">

<h2>Bảng giá tour</h2>

<table>

<tr>
<th>Tour</th>
<th>Thời gian</th>
<th>Giá</th>
</tr>

<tr>
<td>Hà Giang 2N1Đ</td>
<td>2 ngày</td>
<td>2.000.000 VNĐ</td>
</tr>

<tr>
<td>Hà Giang 3N2Đ</td>
<td>3 ngày</td>
<td>3.500.000 VNĐ</td>
</tr>

<tr>
<td>Hà Giang 4N3Đ</td>
<td>4 ngày</td>
<td>5.000.000 VNĐ</td>
</tr>

</table>

</section>

<!-- GALLERY -->

<section id="gallery">

<h2>Thư viện ảnh</h2>

<div class="gallery">

<img src="https://images.unsplash.com/photo-1544735716-392fe2489ffa">
<img src="https://images.unsplash.com/photo-1501785888041-af3ef285b470">
<img src="https://images.unsplash.com/photo-1526779259212-939e64788e3c">
<img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee">

</div>

</section>

<!-- CONTACT -->

<section id="contact">

<h2>Liên hệ</h2>

<form>

<input type="text" placeholder="Tên của bạn">

<input type="email" placeholder="Email">

<textarea placeholder="Nội dung"></textarea>

<button>Gửi</button>

</form>

</section>

<footer>

<p>© 2026 Ha Giang Travel</p>

</footer>

</body>
</html>
