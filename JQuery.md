<!DOCTYPE html>
  <head>
    <meta charset="utf-8">
    <title>Product Card with Fly Cart Animation | WebDesign</title>
    <link rel="stylesheet" href="style.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.3/css/all.min.css"/>
    <script src="https://code.jquery.com/jquery-3.5.1.min.js"></script>
    <script src="https://code.jquery.com/ui/1.12.1/jquery-ui.js"></script>
  </head>
  <body>
    <div class="wrapper">
      <div class="cart-nav">
        <div class="icon">
          <i class="fas fa-shopping-cart"></i>
          <span>Cart</span>
        </div>
        <div class="item-count">0</div>
      </div>
      <div class="card">
        <img src="images/psychology.png" alt="">
        <div class="content">
          <div class="row">
            <div class="details">
              <span>Reserve Course</span>
              <p>Psychology</p>
            </div>
            <div class="reserve">Reserve</div>
          </div>
          <div class="buttons">
            <button> Reserve Now</button>
            <button class="cart-btn">Add to Cart</button>
          </div>
        </div>
      </div>
      <div class="card">
        <img src="images/nursing.png" alt="">
        <div class="content">
          <div class="row">
            <div class="details">
              <span>Nursing</span>
              <p>Nursing</p>
            </div>
            <div class="price">Price</div>
          </div>
          <div class="buttons">
            <button>Buy Now</button>
            <button class="cart-btn">Add to Cart</button>
          </div>
        </div>
      </div>
      <div class="card">
        <img src="images/odontology.png" alt="">
        <div class="content">
          <div class="row">
            <div class="details">
              <span>Apple Odontology</span>
              <p>Odontology</p>
            </div>
            <div class="price">Price</div>
          </div>
          <div class="buttons">
            <button>Buy Now</button>
            <button class="cart-btn">Add to Cart</button>
          </div>
        </div>
      </div>
    </div>
    <script src="script.js"></script>
  </body>
</html>