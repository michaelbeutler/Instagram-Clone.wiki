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

