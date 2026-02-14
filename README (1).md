# HTML_Form_with-_CSS.-
<!-- ========================= -->
<!-- index.htm -->
<!-- ========================= -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>HTML Form with CSS</title>
    <link rel="stylesheet" href="styles.css">
    <script defer src="script.js"></script>
</head>
<body>

<div class="container">
    <h1>User Information Form</h1>

    <form action="results.html" method="GET">

        <!-- Text Input -->
        <label for="fname">First Name</label>
        <input type="text" id="fname" name="fname" required>

        <!-- Password -->
        <label for="password">Password</label>
        <input type="password" id="password" name="password" required>

        <!-- Email -->
        <label for="email">Email</label>
        <input type="email" id="email" name="email">

        <!-- Number -->
        <label for="age">Age</label>
        <input type="number" id="age" name="age" min="1" max="120">

        <!-- Date -->
        <label for="dob">Date of Birth</label>
        <input type="date" id="dob" name="dob">

        <!-- Radio Buttons -->
        <p>Gender</p>
        <div class="inline">
            <label><input type="radio" name="gender" value="Male"> Male</label>
            <label><input type="radio" name="gender" value="Female"> Female</label>
            <label><input type="radio" name="gender" value="Other"> Other</label>
        </div>

        <!-- Checkboxes -->
        <p>Interests</p>
        <div class="inline">
            <label><input type="checkbox" name="interests" value="Coding"> Coding</label>
            <label><input type="checkbox" name="interests" value="Gaming"> Gaming</label>
            <label><input type="checkbox" name="interests" value="Music"> Music</label>
        </div>

        <!-- Dropdown -->
        <label for="country">Country</label>
        <select id="country" name="country">
            <option value="">Select Country</option>
            <option>United States</option>
            <option>Canada</option>
            <option>United Kingdom</option>
        </select>

        <!-- Textarea -->
        <label for="comments">Comments</label>
        <textarea id="comments" name="comments" rows="4"></textarea>

        <!-- Range -->
        <label for="satisfaction">Satisfaction Level</label>
        <input type="range" id="satisfaction" name="satisfaction" min="0" max="10">

        <!-- Color Picker -->
        <label for="color">Favorite Color</label>
        <input type="color" id="color" name="color">

        <!-- Submit -->
        <button type="submit">Submit Form</button>

    </form>
</div>

</body>
</html>


<!-- ========================= -->
<!-- results.html -->
<!-- ========================= -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Form Results</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>

<div class="container">
    <h1>Submitted Results</h1>

    <p>Your form has been submitted successfully.</p>

    <a class="back-link" href="index.htm">⬅ Back to Form</a>
</div>

</body>
</html>


<!-- ========================= -->
<!-- styles.css -->
<!-- ========================= -->
body {
    margin: 0;
    font-family: Arial, Helvetica, sans-serif;
    background: linear-gradient(135deg, #4facfe, #00f2fe);
    color: #333;
}

.container {
    max-width: 700px;
    margin: 40px auto;
    background: #ffffff;
    padding: 30px;
    border-radius: 12px;
    box-shadow: 0 10px 25px rgba(0,0,0,0.2);
}

h1 {
    text-align: center;
    color: #0a3d62;
}

form {
    display: flex;
    flex-direction: column;
}

label, p {
    margin-top: 15px;
    font-weight: bold;
}

input, select, textarea {
    margin-top: 5px;
    padding: 10px;
    border-radius: 8px;
    border: 1px solid #ccc;
    font-size: 14px;
}

.inline {
    display: flex;
    gap: 15px;
    flex-wrap: wrap;
}

button {
    margin-top: 25px;
    padding: 12px;
    border: none;
    border-radius: 10px;
    background: #4facfe;
    color: white;
    font-size: 16px;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    background: #0a3d62;
}

.back-link {
    display: inline-block;
    margin-top: 20px;
    text-decoration: none;
    background: #4facfe;
    color: white;
    padding: 10px 15px;
    border-radius: 8px;
}

.back-link:hover {
    background: #0a3d62;
}


<!-- ========================= -->
<!-- script.js -->
<!-- ========================= -->
// Intro level exercise — no processing required yet
// File included to satisfy project structure

console.log("Form project loaded successfully.");
