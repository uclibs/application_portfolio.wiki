rails console

email_address = "user@example.com"

user = User.find_by_email(email_address)

user.roles = "admin"

user.save