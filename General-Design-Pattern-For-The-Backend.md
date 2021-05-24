The main backend folders for implementation are:

```
/star_tides/
   api/
   core/
   services/
```

`api` contains `routes` and `controllers`, as well as all parts related to permissioning and authentication. The `routes` are contained in what's called a `blueprint`. In short, `blueprints` are related endpoints ([read more about them here](https://flask.palletsprojects.com/en/2.0.x/blueprints/)) of the application. For example, all routes pertaining to authentication like logging in with basic auth, oauth2, creating a new user, updating a password, etc will live in the `auth` blueprint. The blueprint is declared in the `auth_route.py` file located [here](https://github.com/STAR-TIDES/kb/blob/main/star_tides/api/routes/auth_route.py) on line 13. It is registered in `create_app`. The `url_prefix` is important. Any route within this blueprint will be prefixed by `/auth`. So, for example, the `/login` route is actually 
`/auth/login`, etc.

The routes in the blueprints themselves should be lean as a bean. They should have the full pathname for the endpoint, any path parameters required, and the HTTP verb. See below for an example.

```py
auth = Blueprint('auth', __name__, url_prefix='/auth')


@auth.route('/login', methods=['POST'])
def login():
    response = LoginController().execute()
    return build_response(response)
```

The login route accepts `POST` requests, calls a controller, and returns a response, that's all a route does. The `build_response` method is one that we built and it simply handles converting the response (a dictionary) into it's HTTP form of a json payload. 

## Controllers
Controllers are routes are tightly bound. Every route will have a corresponding controller, and vice versa. It is a one to one relationship. Controllers call an action or set of actions to carry out the functionality of the endpoint. Actions are defined in the next section. 


Controllers all inherit from `Controller` located [here](https://github.com/STAR-TIDES/kb/blob/main/star_tides/api/controllers/base_controller.py). The base controller contains static methods that are inherited into the child controllers. The methods currently written deal almost entirely with HTTP related content. For example, getting a request body, processing a basic authentication header, etc. 


Below is an example of the [login controller](https://github.com/STAR-TIDES/kb/blob/main/star_tides/api/controllers/auth_controller.py#L7)
It makes a call to the Controller super class to decode the username and password from the request header, and then calls the LoginUserAction to issue a JWT and a refresh token.
```py
class LoginController(Controller):
    ''' Controller to handle basic auth login (username and password)
    '''
    def process_request(self) -> dict:
        username, password = self.process_basic_auth()
        jwt, refresh = LoginUserAction(username, password).execute()
        return {
            'jwt': jwt,
            'refresh_token': refresh
        }
```

Every controller method needs to implement the `process_request` method because that's what the `execute` method defined in the `Controller` class calls. The implementation of calling the `process_request` method is [here](https://github.com/STAR-TIDES/kb/blob/main/star_tides/api/controllers/base_controller.py#L34). 

## Actions
Actions are self contained pieces of business logic. Say for example: getting a user, logging a user in, retrieving a guide, etc. Actions are controller agnostic because they represent business logic. Lots of controllers may need to share the same business logic, and therefore should be callable without any context from the controller other than what's explicitly required to do the action. Actions can be called by controllers, or from other actions. Below is an example of an action. It follows the same principles as the base controller / child controller, but instead of `process_request`, the method is named `run`.

An action can call other actions of interfaces to interact with the database. Interfaces are defined in the next section. Below is an example of an action.

```py 
class CreateUserAction(Action):
    ''' Action to create a user

    Args:
        first_name: string. First name of the user.
        last_name: string. Last name of the user.
        email: string. Email of the user.
        password: string. Password of the user.

    Returns:
        A dictionary of the created user

    Raises:
        None

    '''
    def __init__(self, first_name, last_name, email, password):
        self.first_name = first_name
        self.last_name = last_name
        self.email = email
        self.password = password

    def run(self):
        salt = bcrypt.gensalt()
        self.password = self.password.encode('utf-8')
        pw_hash = bcrypt.hashpw(self.password, salt)
        user = UserInterface.create_user(
            self.first_name,
            self.last_name,
            self.email,
            pw_hash
        )
        return user
```