# Competencies Module 151 GIBM
I built this project for the school and had to achive some competencies. I was lucky, so i was allowed to built my project with python and not with php because i already know the basics of php.

## Form Validation
The server side validation will mostly be done by django but there are some special cases where i had to program by my self.

### Server side
As mentioned before the you can let django manage the server side validation by defining the validation in the model.
``` python
# User Model
avatar = models.ImageField(upload_to='avatars/', default='avatars/default.jpg', null=True, blank=True)
```
- `null` can be `true` or `false` and is if it is set to  `true` the value cant be `null`
- `blank` can be `true` or `false` and is if it is set to  `true` the value cant be empty

### Client side
In this project i used the HTML attributes to validate the input on the client side. Additional you could add JQuery Validate to create messages by your own.
Mabye this will be implemented in a other version.

``` html
<input type="text" name="username" maxlength="150" autofocus="" class="form-control" placeholder="Username" required="" id="id_username">
```
See the complet list of HTML validation inputs: [View more](https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/Form_validation)

## Session Handling
This will also be handled by django. Django also implements a CSFR Toke protection to encounter cross site attaks.
In thise project i only used sessions to authenticate so i didnt had to change any thing in the session engine settings.

Because of the CSFR Token i had to sent this for every request including AJAX requests.
For this is used the following script:
``` javascript
function getCookie(name) {
    var cookieValue = null;
    if (document.cookie && document.cookie !== '') {
        var cookies = document.cookie.split(';');
        for (var i = 0; i < cookies.length; i++) {
            var cookie = jQuery.trim(cookies[i]);
            // Does this cookie string begin with the name we want?
            if (cookie.substring(0, name.length + 1) === (name + '=')) {
                cookieValue = decodeURIComponent(cookie.substring(name.length + 1));
                break;
            }
        }
    }
    return cookieValue;
}
var csrftoken = getCookie('csrftoken');
function csrfSafeMethod(method) {
    // these HTTP methods do not require CSRF protection
    return (/^(GET|HEAD|OPTIONS|TRACE)$/.test(method));
}

$.ajaxSetup({
    beforeSend: function (xhr, settings) {
        if (!csrfSafeMethod(settings.type) && !this.crossDomain) {
            xhr.setRequestHeader("X-CSRFToken", csrftoken);
        }
    }
});
```

## SQL Injection
Djnago uses an OR Mapper so i didnt had to handle the sql querys and the code is also secure.
For more details visit the django documentation for secruity: [Show more](https://docs.djangoproject.com/en/2.2/topics/security/)

## Cross site scripting (XSS) protection
Django handles also this in case you want to have an input which shouldnt be touched by django you can use  `is_safe` so django wont parse this to a non script string.
I used this for the password.

## Register and Login
Django implements by default a relative good user model but for this project i needed some special fields. So i created my own custom user modell and user manager.

``` python
class User(AbstractBaseUser, PermissionsMixin):
    username = models.CharField(max_length=50, unique=True)
    slug = models.SlugField(default='', unique=True)
    email = models.EmailField(_('email address'), unique=True)
    first_name = models.CharField(_('first name'), max_length=30, blank=True)
    last_name = models.CharField(_('last name'), max_length=30, blank=True)
    date_joined = models.DateTimeField(_('date joined'), auto_now_add=True)
    is_active = models.BooleanField(_('active'), default=True)
    is_staff = models.BooleanField(_('staff'), default=False)
    avatar = models.ImageField(upload_to='avatars/', default='avatars/default.jpg', null=True, blank=True)
    bio = models.TextField(max_length=100, blank=True)
    bp = models.BooleanField(default=False)
    fullname = models.CharField(max_length=30, blank=True)

    objects = UserManager()

    USERNAME_FIELD = 'username'
    REQUIRED_FIELDS = ['email']

    def getFollowers(self):
        return self.followers.all()

    def getFollowing(self):
        return self.following.all()

    def isAllowed(self, user):
        following = False
        for r in self.getFollowers():
            if r.accepted and r.follower == user:
                following = True
            else:
                following = False
        if self.bp or following or self == user:
            return True
        else:
            return False

    def save(self, *args, **kwargs):
        self.slug = slugify(self.username)
        #self.set_password(self.password)
        super(User, self).save(*args, **kwargs)

    class Meta:
        verbose_name = _('user')
        verbose_name_plural = _('users')

    def get_full_name(self):
        return self.username

    def get_short_name(self):
        return self.username

    def get_absolute_url(self):
        return reverse("profile", kwargs={"slug": self.slug})
```

For the registration i could use a custom form and let it validate automaticly.

``` python
def register(request):
    if request.method == 'POST':
        form = CustomUserCreationForm(request.POST)
        if form.is_valid():
            form.save()
            username = form.cleaned_data.get('username')
            email = form.cleaned_data.get('email')
            raw_password = form.cleaned_data.get('password1')
            user = User(username=username, password=raw_password, email=email)
            return redirect('home')
    else:
        form = CustomUserCreationForm()
    return render(request, 'accounts/register.html', {'form': form})
```

``` python
class CustomUserCreationForm(UserCreationForm):

    class Meta(UserCreationForm):
        model = User
        fields = ('username', 'email')
```

For the login the same.

## Posts
For each table in the database you have to create a modell in the `modesl.py`.
So i created a post modell and also the dependencies:
``` python
class Post(models.Model):
    account         = models.ForeignKey(User, on_delete=models.CASCADE, related_name='posts', default=1)
    caption         = models.CharField(max_length=100, blank=True)
    location        = models.ForeignKey('Location', on_delete=models.CASCADE, blank=True)
    image           = models.ImageField(upload_to=user_post_path, height_field=None, width_field=None, max_length=None)
    date            = models.DateTimeField(auto_now=False, auto_now_add=False)

    def __str__(self):
        return self.caption

    def get_absolute_url(self):
        return reverse("Post_detail", kwargs={"pk": self.pk})


class Location(models.Model):
    name            = models.CharField(max_length=50)
    slug            = models.SlugField()

    def __str__(self):
        return self.name

    def get_absolute_url(self):
        return reverse("Location_detail", kwargs={"slug": self.slug})

class Comment(models.Model):
    account = models.ForeignKey(User, on_delete=models.CASCADE, related_name='comments', default=1)
    post = models.ForeignKey('Post', on_delete=models.CASCADE, related_name='comments', default=1)
    text = models.TextField(max_length=50, blank=False)

    def __str__(self):
        return self.text

    def get_absolute_url(self):
        return reverse("Comment_detail", kwargs={"pk": self.pk})

class Like(models.Model):
    account = models.ForeignKey(User, on_delete=models.CASCADE, related_name='likes', default=1)
    post = models.ForeignKey('Post', on_delete=models.CASCADE, related_name='likes', default=1)

    def __str__(self):
        return self.account.username + ' > ' + self.post.caption

    def get_absolute_url(self):
        return reverse("like_detail", kwargs={"pk": self.pk})
```