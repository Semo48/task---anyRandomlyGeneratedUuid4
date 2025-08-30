<script>
  import { onMount } from 'svelte';
    import "../global.css";

  onMount(() => {
    // Check if Google Maps script already exists
    if (!window.google) {
      const script = document.createElement('script');
      script.src = `https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY`; 
      script.async = true;
      document.head.appendChild(script);
    }
  });
</script>


<slot />

