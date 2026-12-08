# Ex09 Event Registration Web Application
## Date:08/12/2026
## Name:JOSHIKA S
## Ref.No:26006014

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Event Registration</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #f3f4ff;
    color: #202044;
}

header {
    background: #211b50;
    color: white;
    padding: 22px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

header h2 {
    font-size: 25px;
}

header a {
    color: white;
    text-decoration: none;
    margin-left: 20px;
}

.hero {
    background: linear-gradient(120deg, #211b50, #6255cf);
    color: white;
    text-align: center;
    padding: 85px 20px;
}

.hero h1 {
    font-size: 44px;
    margin-bottom: 18px;
}

.hero p {
    font-size: 17px;
    line-height: 1.7;
}

.hero button {
    margin-top: 25px;
    padding: 14px 30px;
    background: #ffcc70;
    border: none;
    border-radius: 7px;
    font-weight: bold;
    cursor: pointer;
}

.container {
    max-width: 950px;
    margin: 45px auto;
    padding: 20px;
}

.section-title {
    text-align: center;
    margin-bottom: 25px;
    font-size: 29px;
}

.events {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 20px;
    margin-bottom: 50px;
}

.event-card {
    background: white;
    border-radius: 12px;
    padding: 25px;
    box-shadow: 0 5px 18px rgba(0,0,0,.08);
}

.event-card h3 {
    color: #5546bd;
    margin: 12px 0;
}

.event-card p {
    color: #666;
    line-height: 1.6;
}

.event-icon {
    font-size: 35px;
}

.form-box {
    background: white;
    max-width: 600px;
    margin: auto;
    padding: 35px;
    border-radius: 14px;
    box-shadow: 0 5px 25px rgba(0,0,0,.08);
}

.form-box h2 {
    text-align: center;
    margin-bottom: 25px;
}

label {
    display: block;
    margin: 14px 0 7px;
    font-weight: bold;
}

input, select {
    width: 100%;
    padding: 13px;
    border: 1px solid #ccc;
    border-radius: 6px;
    font-size: 15px;
}

.register-btn {
    width: 100%;
    margin-top: 25px;
    padding: 14px;
    border: none;
    border-radius: 6px;
    background: #5546bd;
    color: white;
    font-size: 17px;
    cursor: pointer;
}

.register-btn:hover {
    background: #382c91;
}

#message {
    text-align: center;
    margin-top: 20px;
    color: green;
    font-weight: bold;
}

footer {
    background: #211b50;
    color: white;
    text-align: center;
    padding: 22px;
    margin-top: 50px;
}

@media(max-width:600px) {
    .hero h1 {
        font-size: 32px;
    }

    header {
        flex-direction: column;
        gap: 12px;
    }

    .form-box {
        padding: 22px;
    }
}
</style>
</head>

<body>

<header>
    <h2>Eventify</h2>
    <nav>
        <a href="#home">Home</a>
        <a href="#events">Events</a>
        <a href="#register">Register</a>
    </nav>
</header>

<section class="hero" id="home">
    <h1>Discover. Connect. Celebrate.</h1>
    <p>
        Join exciting events, meet new people and explore
        amazing opportunities.<br>
        Register today and be part of the experience!
    </p>
    <button onclick="document.getElementById('register').scrollIntoView({behavior:'smooth'})">
        Register Now
    </button>
</section>

<div class="container" id="events">

    <h2 class="section-title">Our Upcoming Events</h2>

    <div class="events">

        <div class="event-card">
            <div class="event-icon">💻</div>
            <h3>Tech Conference</h3>
            <p>Explore modern technology, AI and future innovations.</p>
            <p><b>Date:</b> January 15, 2027</p>
        </div>

        <div class="event-card">
            <div class="event-icon">🎨</div>
            <h3>Creative Workshop</h3>
            <p>Learn creative design, UI/UX and digital skills.</p>
            <p><b>Date:</b> January 20, 2027</p>
        </div>

        <div class="event-card">
            <div class="event-icon">🚀</div>
            <h3>Startup Meetup</h3>
            <p>Connect with entrepreneurs and share new ideas.</p>
            <p><b>Date:</b> January 25, 2027</p>
        </div>

    </div>

    <section id="register">
        <div class="form-box">
            <h2>Event Registration Form</h2>

            <form id="registrationForm">

                <label for="name">Full Name</label>
                <input type="text" id="name" placeholder="Enter your name" required>

                <label for="email">Email Address</label>
                <input type="email" id="email" placeholder="Enter your email" required>

                <label for="phone">Phone Number</label>
                <input type="tel" id="phone"
                       placeholder="Enter 10-digit phone number"
                       pattern="[0-9]{10}" required>

                <label for="event">Select Event</label>
                <select id="event" required>
                    <option value="">Choose an event</option>
                    <option>Tech Conference</option>
                    <option>Creative Workshop</option>
                    <option>Startup Meetup</option>
                </select>

                <button type="submit" class="register-btn">
                    Submit Registration
                </button>

            </form>

            <p id="message"></p>
        </div>
    </section>

</div>

<footer>
    <p>© 2026 Eventify | Event Registration Website</p>
    <p>Designed and Developed for Exercise 09</p>
</footer>

<script>
document.getElementById("registrationForm")
.addEventListener("submit", function(e) {

    e.preventDefault();

    const name = document.getElementById("name").value.trim();
    const email = document.getElementById("email").value.trim();
    const phone = document.getElementById("phone").value.trim();
    const event = document.getElementById("event").value;

    const registration = {
        name: name,
        email: email,
        phone: phone,
        event: event,
        registeredAt: new Date().toISOString()
    };

    const registrations = JSON.parse(
        localStorage.getItem("registrations") || "[]"
    );

    registrations.push(registration);

    localStorage.setItem(
        "registrations",
        JSON.stringify(registrations)
    );

    document.getElementById("message").textContent =
        "Registration successful! Thank you, " + name + ".";

    this.reset();
});
</script>

</body>
</html>

## OUTPUT:
```
Screenshot (56).png
Screenshot (57).png
Screenshot (55).png

```



## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
