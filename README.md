# -FF-Hacker-Detector-
It Can detec


Copy code
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Free Fire Hacker ID Detector</title>
    <style>
        body { font-family: Arial, sans-serif; background-color: #f0f0f0; text-align: center; padding: 20px; }
        h1 { color: #ff4500; } /* Free Fire theme color */
        input, button { padding: 10px; margin: 10px; }
        button { background-color: #ff4500; color: white; border: none; cursor: pointer; }
        #result { margin-top: 20px; font-weight: bold; }
    </style>
</head>
<body>
    <h1>Free Fire Hacker ID Detector</h1>
    <p>Enter a Free Fire Player ID to check if it's associated with hacking/cheating.</p>
    <input type="text" id="playerId" placeholder="e.g., 1234567890" maxlength="10">
    <button onclick="detectHacker()">Detect Hacker</button>
    <div id="result"></div>

    <script>
        // Mock database of "hacked" IDs (replace with real data or API)
        const hackedIds = ["1234567890", "0987654321", "1111111111"]; // Example IDs

        function detectHacker() {
            const id = document.getElementById('playerId').value.trim();
            const resultDiv = document.getElementById('result');
            
            if (!id) {
                resultDiv.innerHTML = "Please enter a valid Player ID.";
                return;
            }
            
            if (hackedIds.includes(id)) {
                resultDiv.innerHTML = "⚠️ This ID is flagged as a potential hacker! Report it in-game.";
                resultDiv.style.color = "red";
            } else {
                resultDiv.innerHTML = "✅ This ID appears clean. No hacking detected.";
                resultDiv.style.color = "green";
            }
        }
    </script>
</body>
</html>
