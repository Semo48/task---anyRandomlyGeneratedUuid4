<script>
  import { onMount } from "svelte";

  onMount(async () => {
    const L = await import("leaflet");
    await import("leaflet/dist/leaflet.css");

   
    delete L.Icon.Default.prototype._getIconUrl;
    L.Icon.Default.mergeOptions({
      iconRetinaUrl: "https://unpkg.com/leaflet@1.9.4/dist/images/marker-icon-2x.png",
      iconUrl: "https://unpkg.com/leaflet@1.9.4/dist/images/marker-icon.png",
      shadowUrl: "https://unpkg.com/leaflet@1.9.4/dist/images/marker-shadow.png",
    });


    const saved = localStorage.getItem("marker-pos");
    const pos = saved ? JSON.parse(saved) : [30.0444, 31.2357];


    const map = L.map("map").setView(pos, 13);

    L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
      attribution: "© OpenStreetMap contributors"
    }).addTo(map);

   
    const marker = L.marker(pos, { draggable: true })
      .addTo(map)
      .bindPopup("اسحبني وغير موقعي")
      .openPopup();

    marker.on("dragend", function (e) {
      const { lat, lng } = e.target.getLatLng();
      localStorage.setItem("marker-pos", JSON.stringify([lat, lng]));
      console.log("Saved position:", lat, lng);
    });
  });
</script>

<style>
  #map {
    height: 500px;
    width: 100%;
  }
</style>

<div id="map"></div>
