<script>
  let count = 0;
  let name = 'world';

  function increment() {
    count += 1;
  }

  function decrement() {
    count -= 1;
  }
</script>

<main>
  <h1>Hello {name}!</h1>
  
  <div class="counter-section">
    <h2>Counter Example</h2>
    <p>Count: {count}</p>
    <div class="buttons">
      <button on:click={increment}>+</button>
      <button on:click={decrement}>-</button>
    </div>
  </div>

  <div class="input-section">
    <h2>Interactive Input</h2>
    <input bind:value={name} placeholder="Enter your name" />
    <p>Hello {name}!</p>
  </div>

  <div class="info-section">
    <h2>About this App</h2>
    <p>This is a simple Svelte application demonstrating:</p>
    <ul>
      <li>Reactive variables</li>
      <li>Event handling</li>
      <li>Two-way data binding</li>
      <li>Component structure</li>
    </ul>
  </div>
</main>

<style>
  main {
    max-width: 800px;
    margin: 0 auto;
    padding: 2rem;
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  }

  h1 {
    color: #ff3e00;
    text-transform: uppercase;
    font-size: 4rem;
    font-weight: 100;
    margin-bottom: 2rem;
    text-align: center;
  }

  h2 {
    color: #333;
    margin-top: 2rem;
    margin-bottom: 1rem;
  }

  .counter-section, .input-section, .info-section {
    background: #f8f9fa;
    padding: 1.5rem;
    border-radius: 8px;
    margin-bottom: 1rem;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  }

  .buttons {
    display: flex;
    gap: 1rem;
    margin-top: 1rem;
  }

  button {
    background: #ff3e00;
    color: white;
    border: none;
    padding: 0.5rem 1rem;
    border-radius: 4px;
    cursor: pointer;
    font-size: 1rem;
    transition: background-color 0.2s;
  }

  button:hover {
    background: #d32f00;
  }

  input {
    padding: 0.5rem;
    border: 1px solid #ddd;
    border-radius: 4px;
    font-size: 1rem;
    margin-right: 1rem;
    width: 200px;
  }

  ul {
    margin: 1rem 0;
    padding-left: 2rem;
  }

  li {
    margin: 0.5rem 0;
    color: #666;
  }

  p {
    color: #333;
    line-height: 1.6;
  }
</style>
