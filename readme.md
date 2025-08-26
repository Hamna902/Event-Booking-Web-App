# EventBuzz 

EventBuzz is a PHP-based  Web App (WA) that allows users to browse events, book their events, and manage their participation.


---

## Features

- Event Booking
- Give Feedback
- Responsive Design (Mobile-Friendly)
- Light/Dark Mode Toggle
- WA Support (Install, Add to Home)
- Review 
- User Ratings

---

## Setup Instructions

1. *Requirements*
   - XAMPP (Apache + MySQL)
   - PHP 7.x or 8.x
   - Modern Browser (Chrome/Edge)

2. *Installation*
   - Place folder in htdocs/ (e.g., C:/xampp/htdocs/eventbuzz)
   - Start Apache and MySQL from XAMPP
   - Open browser and go to:  
     http://localhost/eventbuzz/
3. *Database Setup*
   - Create database eventbuzz
   - Import the provided SQL dump (if available)
   - Or create these tables manually:
     - bookings (id, username, phone, city, event_date, package_name)
     - meassages (id, name, email, phone, subject, message)
     - ratings (id, ratings)

---

## Project Structure

- index.php - Main landing page
- login.php - Auth pages
- style.css - Main styling
- manifest.json / service-worker.js - WA config

---

## 📸 Preview

![Project Interface](images/preview.png)

---

## Authors

- Created by HAMNA NAZAR
- Co Partner ASHUB SHAFQAT

---

## License

This project is for educational purposes only.

---