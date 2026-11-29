<section id="gallery">
  <h2>Project Gallery</h2>
  <p>Actual photographs of our RECYX smart reverse vending machine.</p>

  <div class="gallery-container">
    <figure>
      <img src="images/project-front.jpg" alt="Complete project">
      <figcaption>Complete Project</figcaption>
    </figure>

    <figure>
      <img src="images/ai-camera.jpg" alt="AI camera">
      <figcaption>AI-Based Waste Identification</figcaption>
    </figure>

    <figure>
      <img src="images/lcd-display.jpg" alt="LCD display">
      <figcaption>LCD Display</figcaption>
    </figure>

    <figure>
      <img src="images/cutting-unit.jpg" alt="Plastic cutting unit">
      <figcaption>Plastic Cutting Mechanism</figcaption>
    </figure>

    <figure>
      <img src="images/reward-system.jpg" alt="Reward dispenser">
      <figcaption>Automatic Reward System</figcaption>
    </figure>
  </div>
</section>

<style>
  #gallery {
    padding: 40px 20px;
    text-align: center;
  }

  .gallery-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 20px;
  }

  .gallery-container figure {
    margin: 0;
    background: #f5f5f5;
    border-radius: 12px;
    overflow: hidden;
  }

  .gallery-container img {
    width: 100%;
    height: 220px;
    object-fit: cover;
    display: block;
  }

  .gallery-container figcaption {
    padding: 12px;
    font-weight: bold;
  }
</style>
