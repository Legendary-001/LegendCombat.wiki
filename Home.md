Welcome to the LegendCombat index.html (NFT section sample):
```html
<section class="gallery">
  <h2>Legendary Heroes</h2>
  <div class="nft-cards">
    <div class="card">
      <img src="images/mansa.png" alt="Mansa Musa" />
      <h3>Mansa Musa</h3>
      <p><strong>Continent:</strong> Africa</p>
      <p>Known for wealth and wisdom.</p>
      <button>View</button>
    </div>
    <!-- More cards here -->
  </div>
</section>
```

style.css (sample for card grid)
```css
.gallery {
  padding: 20px;
  background: #111;
  color: #fff;
}
.nft-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 20px;
}
.card {
  background: #222;
  border-radius: 10px;
  padding: 15px;
  text-align: center;
}
.card img {
  width: 100%;
  border-radius: 8px;
}
```

script.js (basic setup):
```js
// You can later fetch NFT data dynamically here
console.log("Gallery loaded");
```
