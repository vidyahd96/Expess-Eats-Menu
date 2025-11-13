<!DOCTYPE html>

<html lang="en">
<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style> body {
font-family: 'Arial', sans-serif; background-color: #f4f4f4; margin: 0;
padding: 0;
}



header {

background-color: #333; color: #fff;
text-align: center; padding: 1em;
}


section { display: flex;
flex-wrap: wrap;
 
justify-content: space-around; padding: 20px;
}



.menu-item {

border: 1px solid #ddd; border-radius: 8px; margin: 10px; padding: 10px;
width: 300px; background-color: #fff;
}


.menu-item img { max-width: 100%; height: auto; border-radius: 4px;
}



.item-name {

font-size: 1.2em; font-weight: bold;
}



.item-price { color: #009688;
font-weight: bold;
}
 


.item-details { margin-top: 8px; display: flex;
justify-content: space-between; align-items: center;
}


.quantity { width: 50px;
text-align: center;

}


.buy-btn {

background-color: #4CAF50; color: white;
padding: 8px 16px; text-align: center; text-decoration: none; display: inline-block; font-size: 14px; margin-top: 8px; cursor: pointer; border: none;
border-radius: 4px;

}

.ordered-btn { background-color: #333;
 
color: white; padding: 8px 16px; text-align: center;
text-decoration: square; display: inline-block; font-size: 25px; margin-top: 10px; cursor: pointer;
border: none; border-radius: 4px;
}



.buy-message { text-align: center; margin-top: 20px; font-size: 2.2em; color: #4CAF50;
}



.ordered-items { display: none;
flex-direction: column; align-items: center; margin-top: 24px;
}

.ordered-items p { margin: 12px;
}
 
</style>

<title>Restaurant Menu</title>
</head>
<body>

<header>
<h1>Our Restaurant</h1>

</header>
<section>
<div class="menu-item">

<img src="C:\Users\Prasad_M_K\OneDrive\Desktop\Html\download.jpeg"alt="Pizza">
<p class="item-name">Margherita Pizza</p>

<p class="item-price">₹250.00</p>
<div class="item-details">
<label for="quantity1">Quantity:</label>

<input type="number" id="quantity1" class="quantity" value="1" min="1">
<button class="buy-btn" onclick="buyItem(1)">Buy</button>

</div>
</div>

<div class="menu-item">
<img src="C:\Users\Prasad_M_K\OneDrive\Desktop\Html\berger.jpeg" alt="Burger">
<p class="item-name">Classic Burger</p>

<p class="item-price">₹180.00</p>
<div class="item-details">

<label for="quantity2">Quantity:</label>

<input type="number" id="quantity2" class="quantity" value="1" min="1">
<button class="buy-btn" onclick="buyItem(2)">Buy</button>

</div>
</div>
 


<div class="menu-item">
<img src="C:\Users\Prasad_M_K\OneDrive\Desktop\Html\old drink.jpeg" alt="Soft Drinks">
<p class="item-name">Assorted Soft Drinks</p>

<p class="item-price">₹50.00</p>

<div class="item-details">

<label for="quantity3">Quantity:</label>
<input type="number" id="quantity3" class="quantity" value="1" min="1">
<button class="buy-btn" onclick="buyItem(3)">Buy</button>

</div>
</div>



<div class="menu-item">
<img src="C:\Users\Prasad_M_K\OneDrive\Desktop\Html\images.jpeg"alt="greek salad">

<p class="item-name">greek salad</p>
<p class="item-price">₹350.00</p>

<div class="item-details">
<label for="quantity4">Quantity:</label>

<input type="number" id="quantity4" class="quantity" value="1" min="1">
<button class="buy-btn" onclick="buyItem(4)">Buy</button>
</div>

</div>



<div class="menu-item">
<img src="C:\Users\Prasad_M_K\OneDrive\Desktop\Html\download (3).jpeg"alt="Ice creams">

<p class="item-name">Ice creams</p>

<p class="item-price">₹100.00</p>
<div class="item-details">
 
<label for="quantity5">Quantity:</label>

<input type="number" id="quantity5" class="quantity" value="1" min="1">
<button class="buy-btn" onclick="buyItem(5)">Buy</button>
</div>

</div>
<div class="menu-item">

<img src="C:\Users\Prasad_M_K\OneDrive\Desktop\Html\images (1).jpeg"alt="Chicken lunch">
<p class="item-name">Chicken lunch</p>
<p class="item-price">₹499.00</p>

<div class="item-details">
<label for="quantity6">Quantity:</label>

<input type="number" id="quantity6" class="quantity" value="1" min="1">
<button class="buy-btn" onclick="buyItem(5)">Buy</button>
</div>

</div>
<div class="menu-item">

<img src="C:\Users\Prasad_M_K\OneDrive\Desktop\Html\download (4).jpeg" alt="Egg breakfast">
<p class="item-name">Egg breakfast</p>

<p class="item-price">₹399.00</p>
<div class="item-details">
<label for="quantity7">Quantity:</label>

<input type="number" id="quantity7" class="quantity" value="1" min="1">
<button class="buy-btn" onclick="buyItem(7)">Buy</button>

</div>

</div>
<div class="menu-item">

<img src="C:\Users\Prasad_M_K\OneDrive\Desktop\Html\download (6).jpeg"alt=" sweet and sour beef soup lunch">
 
<p class="item-name">sweet and sour beef soup lunch</p>

<p class="item-price">₹599.00</p>
<div class="item-details">
<label for="quantity8">Quantity:</label>

<input type="number" id="quantity8" class="quantity" value="1" min="1">
<button class="buy-btn" onclick="buyItem(8)">Buy</button>

</div>
</div>



<div class="menu-item">
<img src="C:\Users\Prasad_M_K\OneDrive\Desktop\Html\images (3).jpeg"alt="Beef stew dinner">

<p class="item-name">Beef stew dinner</p>
<p class="item-price">₹599.00</p>
<div class="item-details">

<label for="quantity9">Quantity:</label>
<input type="number" id="quantity9" class="quantity" value="1" min="1">

<button class="buy-btn" onclick="buyItem(9)">Buy</button>
</div>

</div>
<div class="menu-item">

<img src="C:\Users\Prasad_M_K\OneDrive\Desktop\Html\images (2).jpeg" alt="spaicy tai chicken dinner">
<p class="item-name">spaicy tai chicken dinner</p>
<p class="item-price">₹699.00</p>

<div class="item-details">
<label for="quantity10">Quantity:</label>
<input type="number" id="quantity10" class="quantity" value="1" min="1">

<button class="buy-btn" onclick="buyItem(10)">Buy</button>
 
</div>

</div>


<div class="menu-item">

<img src="C:\Users\Prasad_M_K\OneDrive\Desktop\Html\images (4).jpeg" alt="Ham and cheese breakfast">
<p class="item-name">Ham and cheese breakfast</p>
<p class="item-price">₹599.00</p>
<div class="item-details">

<label for="quantity11">Quantity:</label>
<input type="number" id="quantity11" class="quantity" value="1" min="1">

<button class="buy-btn" onclick="buyItem(11)">Buy</button>
</div>
</div>

<div class="menu-item">

<img src="C:\Users\Prasad_M_K\OneDrive\Desktop\Html\download(1).jpeg"alt="Thandoori roti">

<p class="item-name">Thandoori roti</p>
<p class="item-price">₹299.00</p>

<div class="item-details">

<label for="quantity12">Quantity:</label>
<input type="number" id="quantity12" class="quantity" value="1" min="1">

<button class="buy-btn" onclick="buyItem(12)">Buy</button>
</div>

</div>




<div class="menu-item">

<img src="C:\Users\Prasad_M_K\OneDrive\Desktop\Html\download (1)(1).jpeg"alt="Dal
 
Makhani">

<p class="item-name">Dal Makhani</p>
<p class="item-price">₹399.00</p>
<div class="item-details">

<label for="quantity13">Quantity:</label>
<input type="number" id="quantity13" class="quantity" value="1" min="1">

<button class="buy-btn" onclick="buyItem(13)">Buy</button>
</div>
</div>



<div class="menu-item">

<img src="C:\Users\Prasad_M_K\OneDrive\Desktop\Html\download (2)(1).jpeg"alt="Punjabi soya chap">
<p class="item-name">Punjabi soya chap</p>

<p class="item-price">₹199.00</p>

<div class="item-details">

<label for="quantity14">Quantity:</label>
<input type="number" id="quantity14" class="quantity" value="1" min="1">

<button class="buy-btn" onclick="buyItem(14)">Buy</button>

</div>
</div>



<div class="menu-item">

<img src="C:\Users\Prasad_M_K\OneDrive\Desktop\Html\images(1).jpeg"alt="Plain sandwich">
<p class="item-name">Plain sandwich</p>
<p class="item-price">₹299.00</p>

<div class="item-details">
<label for="quantity15">Quantity:</label>
 
<input type="number" id="quantity15" class="quantity" value="1" min="1">

<button class="buy-btn" onclick="buyItem(15)">Buy</button>
</div>
</div>

<div class="menu-item">
<img src="C:\Users\Prasad_M_K\OneDrive\Desktop\Html\download (3)(1).jpeg"alt="Moton thandoori">
<p class="item-name">Moton thandoori</p>

<p class="item-price">₹499.00</p>

<div class="item-details">

<label for="quantity16">Quantity:</label>

<input type="number" id="quantity16" class="quantity" value="1" min="1">
<button class="buy-btn" onclick="buyItem(16)">Buy</button>
</div>

</div>
<!-- Add more items as needed -->

</section>
<div id="buyMessage" class="buy-message"></div>

<button class="ordered-btn" onclick="showOrderedItems()">Ordered Items</button><div class="ordered-items" id="orderedItems">
<!-- Display ordered items here -->

</div>
<script>

var purchasedItems = []; function buyItem(itemId) {
var quantity = parseInt(document.getElementById(`quantity${itemId}`).value, 10); var itemName = document.querySelector(`.menu-item:nth-child(${itemId}) .item-
name`).textContent;
 
var itemPrice = parseFloat(document.querySelector(`.menu-item:nth-child(${itemId}) .item- price`).textContent.replace('₹', ''));

// Check if the item is already purchased

var existingItem = purchasedItems.find(item => item.name === itemName);



if (existingItem) {

// If the item exists, update the quantity and total price existingItem.quantity += quantity;
existingItem.totalPrice = (existingItem.quantity * itemPrice).toFixed(2);
} else {

// If the item is new, add it to the purchased items array var purchaseData = {
name: itemName, quantity: quantity,
price: itemPrice.toFixed(2),

totalPrice: (quantity * itemPrice).toFixed(2),
};

purchasedItems.push(purchaseData);

}



document.getElementById('buyMessage').innerHTML = ` Thank you for Ordering.You have successfully buy ${quantity} ${itemName}(s).`;
}


function showOrderedItems() {

var orderedItemsDiv = document.getElementById('orderedItems'); orderedItemsDiv.innerHTML = '';
 
if (purchasedItems.length > 0) { purchasedItems.forEach(item => {
var pElement = document.createElement('p');

pElement.textContent = `${item.quantity} ${item.name}(s) - ₹${item.totalPrice}`; orderedItemsDiv.appendChild(pElement);
});

} else {
var pElement = document.createElement('p'); pElement.textContent = 'No items ordered yet.'; orderedItemsDiv.appendChild(pElement);
}

orderedItemsDiv.style.display = 'flex';
}
</script>

</body>
</html>
