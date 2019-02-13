37 lab readings


The react cookie library lets you manage cookies in react

To install run npm install react-cookie

You can give access to your cookies by passing cookies as a prop or allCookies which is all your cookies

The readme says to never parse or convert the cookie to an object no matter what.

the basic methods are the following:
	get(name, [options]) retrieves a cookie by name
	gatAll([options]) retrieves all cookies
	set(name, value, [options]) sets a cookie
	remove(name, [options]) removes a cookie

the cool thing about react-cookies is that it is essentially a context file so to use it you simply import it into a file and then you can wrap whatever you want with <CookiesProvider> and have cookie context.

Inside the component class add the following line:
 static propTypes = {cookies: instanceOf(Cookies).isRequired}

in the state you can set a property like this:
const {cookies} = props;

this.state = {
	name: cookies.get('name) || 'Ben'
}

