<template>
    <footer class="footer">
      <div class="footer-content">
        <p>&copy; 2025 Library Management System. All Rights Reserved.</p>
        <div class="social-links">
          <a href="https://www.facebook.com/hoctructuyen.edu.vn" target="_blank">
            <img src="https://cdn-icons-png.flaticon.com/512/733/733547.png" alt="Facebook"> Facebook
          </a>
          <a href="mailto:thanhhuu467@gmail.com">
            <img src="https://cdn-icons-png.flaticon.com/512/732/732200.png" alt="Email"> Email
          </a>
        </div>
      </div>
    </footer>
  </template>
  
  <script>
  export default {
    name: "FooterComponent"
  };
  </script>
  
  <style scoped>
  .footer {
    background-color: #f8f9fa;
    padding: 15px 0;
    text-align: center;
    border-top: 2px solid #007bff;
  }
  
  .footer-content {
    display: flex;
    flex-direction: column;
    align-items: center;
  }
  
  .social-links a {
    margin: 5px;
    text-decoration: none;
    font-weight: bold;
    color: #007bff;
  }
  
  .social-links img {
    width: 20px;
    height: auto;
    margin-right: 5px;
  }
  </style>
  