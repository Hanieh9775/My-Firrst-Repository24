<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Modern Note App</title>
    <style>
        body {
            background-color: #0f0f0f;
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            color: #fff;
        }
        .container {
            width: 90%;
            max-width: 500px;
            background: #1c1c1c;
            padding: 20px;
            border-radius: 16px;
            box-shadow: 0 0 15px #00eaff;
        }
        h2 {
            text-align: center;
            color: #00eaff;
            margin-bottom: 15px;
        }
        textarea {
            width: 100%;
            height: 300px;
            background: #000;
            color: #fff;
            border: 2px solid #00eaff;
            border-radius: 10px;
            padding: 10px;
            font-size: 16px;
            outline: none;
            resize: none;
        }
        button {
            width: 100%;
            margin-top: 15px;
            padding: 12px;
            background: #00eaff;
            border: none;
            border-radius: 10px;
            font-size: 18px;
            font-weight: bold;
            color: #000;
            cursor: pointer;
            transition: 0.3s;
        }
        button:hover {
            background: #0088aa;
        }
    </style>
</head>
<body>

    <div class="container">
        <h2>📝 Note Saver App</h2>
        <textarea id="noteInput" placeholder="Write anything here..."></textarea>
        <button onclick="saveNote()">Save Note</button>
    </div>

    <script>
        const noteInput = document.getElementById('noteInput');

        window.onload = () => {
            const saved = localStorage.getItem("userNote");
            if (saved) noteInput.value = saved;
        };

        function saveNote() {
            localStorage.setItem("userNote", noteInput.value);
            alert("✅ Your note has been saved!");
        }
    </script>

</body>
</html>
