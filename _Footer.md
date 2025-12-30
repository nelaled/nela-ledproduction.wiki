*{box-sizing:border-box;font-family:Arial,Helvetica,sans-serif}
body{margin:0;color:#222}
a{text-decoration:none;color:inherit}

header{
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding:15px 20px;
  background:#0b1c2d;
  color:#fff;
}
nav a{margin-left:15px;font-weight:bold}

.hero{
  padding:90px 20px;
  text-align:center;
  background:linear-gradient(120deg,#c00,#004aad);
  color:#fff;
}

.section{padding:50px 20px}
.grid{
  display:grid;
  gap:20px;
}
.card{
  background:#f4f4f4;
  padding:30px;
  border-left:5px solid gold;
}

.contact{
  display:flex;
  flex-direction:column;
  gap:30px;
}

form input,form textarea{
  width:100%;
  padding:12px;
  margin-bottom:10px;
}
button{
  background:#c00;
  color:#fff;
  border:none;
  padding:12px;
  cursor:pointer;
}

footer{
  background:#0b1c2d;
  color:#fff;
  text-align:center;
  padding:20px;
}

@media(min-width:768px){
  .grid{grid-template-columns:repeat(3,1fr)}
  .contact{flex-direction:row}
  .contact > div{width:50%}
}
