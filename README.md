# Sant
Website 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>DJ Bravo | Champion Official</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Poppins', sans-serif;
    }
    
    body {
      background: #0a0a0a;
      color: #fff;
      line-height: 1.6;
    }
    
    header {
      background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)), 
                  url('https://images.unsplash.com/photo-1574629810360-7efbbe195018?w=1200') center/cover;
      height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 20px;
    }
    
    nav {
      position: fixed;
      top: 0;
      width: 100%;
      background: rgba(0,0,0,0.9);
      padding: 15px 5%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      z-index: 100;
    }
    
    .logo {
      font-size: 24px;
      font-weight: 700;
      color: #FFD700;
    }
    
    .logo span {
      color: #FF4500;
    }
    
    nav ul {
      display: flex;
      list-style: none;
      gap: 30px;
    }
    
    nav a {
      color: #fff;
      text-decoration: none;
      font-weight: 500;
      transition: 0.3s;
    }
    
    nav a:hover {
      color: #FFD700;
    }
    
    .hero h1 {
      font-size: 4rem;
      margin-bottom: 10px;
      color: #FFD700;
      text-shadow: 2px 2px 10px #000;
    }
    
    .hero p {
      font-size: 1.5rem;
      margin-bottom: 30px;
      color: #FF4500;
      font-weight: 600;
    }
    
    .btn {
      background: #FFD700;
      color: #000;
      padding: 12px 30px;
      border: none;
     
