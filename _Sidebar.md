<label for="customRange">Value: <span id="rangeValue">50</span></label>
<input type="range" id="customRange" min="0" max="100" value="50">

<script>
  const slider = document.getElementById('customRange');
  const output = document.getElementById('rangeValue');

  // Update the output value when slider changes
  slider.addEventListener('input', function() {
    output.textContent = this.value;
  });
</script>