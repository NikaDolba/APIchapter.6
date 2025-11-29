დავაინსტალირეტ venv შემდეგ გავაქტიურეტ ის შემდეგ დავაინსტალირეტ დჯანგო შემდეგ დავიწყეთ პროექტი django_project .
შემდეგ შევქმენით აპლიკაცია accounts და ის დავამატეტ setting.py ში შემდეგ accounts/models.py ში შევქმენით კლასსი CustomUser 
; შემდეგ django_project/setting.py ში დავამატეტ AUTH_USER_MODEL = "accounts.CustomUser"
გავაკეთეთ მიგრაცია შევქმენით სუპერ უსერი ჩავრთეთ სერვერი აპლიკაცია accounts ში forms.pyში შევქმენით კლასსი
CustomUserCreationForm და CustomUserChangeForm ასევე accounts/admin.py ში შევქმენით CustomUserAdmin
შემდეგ შევქმენით აპლიკაცია posts ისიც დავამატეტ settin.py ში შემდეგ posts/models.py ში შევქმენით კალსსი 
post და მას მივანიჭეთ ფუნქცია __str__ რომელიც აბრუნებს titls შემდეგ დავამატა posts djangoadminstarationში
შემდეგ გავაკეთეთ testsები ამის შემდეგ დავაინსტალირეტ djangoframework დავამატეტ მისი მონაცემები settings.pyში
შემდეგ posts.urls დავაიმპორტეტ postlist .postdetail და გავუწერეთ შესაბამისი კოდი
შემდეგ შევქმენით serializer.py რომელიც მონაცემებს გარდაქმნის შემდეგ posts.views ში შევქმენით კლასსი postlist, postdetail 
შემდეგ დავაინსტალირეტ django-cors-headers და ისიც ავსახეთ settings.py ში 
ბოლოს ავტვირთეთ პროექტი GITHUBზე
