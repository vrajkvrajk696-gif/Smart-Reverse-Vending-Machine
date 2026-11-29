<section id="gallery">
  <h2>Project Gallery</h2>
  <p>Different views of our RECYX Smart Reverse Vending Machine.</p>

  <div class="gallery-container">

    <figure>
      <img src="images/frontview-display.jpg"
           alt="Front view showing the LCD display">
      <figcaption>Front View – LCD Display</figcaption>
    </figure>

    <figure>
      <img src="images/backview-circuitconnection.jpg"
           alt="Back view showing circuit connections">
      <figcaption>Back View – Circuit Connections</figcaption>
    </figure>

    <figure>
      <img src="images/sideview-reward_dispence.jpg"
           alt="Side view showing reward dispensing mechanism">
      <figcaption>Side View – Reward Dispensing System</figcaption>
    </figure>

    <figure>
      <img src="images/topview.jpg"
           alt="Top view of the project">
      <figcaption>Top View – Project Structure</figcaption>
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
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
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
    height: 250px;
    object-fit: cover;
    display: block;
  }

  .gallery-container figcaption {
    padding: 12px;
    font-weight: bold;
  }
</style>
