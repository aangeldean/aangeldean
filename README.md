<!DOCTYPE html>
<html>
<head>
<style>
  body { font-family: monospace; font-size: 24px; padding: 20px; }
  .cursor { animation: blink 0.8s infinite; }
  @keyframes blink { 50% { opacity: 0; } }
</style>
</head>
<body>

  <span id="typewriter"></span><span class="cursor">|</span>

  <script>
    const text = "Hello, welcome to my project!";
    let index = 0;

    function type() {
      if (index < text.length) {
        document.getElementById("typewriter").textContent += text.charAt(index);
        index++;
        setTimeout(type, 100); // Speed in milliseconds
      }
    }
    type();
  </script>

</body>
</html>
