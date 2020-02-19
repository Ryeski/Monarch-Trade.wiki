# Website Pages:
Landing Page

Login/Sign In Page

Listings Page Hub (use side drop down bar to cycle through listing types)
* Buy/Sell Listings
* Tutor Listings
* Book Listings

Item Information Page

Tutor Information Page

Book Information Page

# Classes:
class User
* Name
* ODU ID
* Student/Staff/Faculty
* Image
* eMail
* Item Listing(s)

class Tutor (inherit from User class)
* Rate
* Description
* Course Specialty
* Review Rating
* Post Age

class Item
* Title
* Image
* Description
* Price
* Post Owner
* Post Age
* Preferred Meeting Location (if relevant)

class Book (inherit from Item class)
* ISBN
* Author
* Edition
