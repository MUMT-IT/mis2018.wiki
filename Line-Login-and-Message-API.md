# Setup Line Login API

Go to https://developers.line.biz/en/docs/line-login/overview/ and follow the instruction.

In a login view redirect a user to the login page.

`line_auth_url = 'https://access.line.me/oauth2/v2.1/authorize?response_type=code&client_id={}&redirect_uri={}&state=494959&scope=profile'
 line_auth_url = line_auth_url.format(LINE_CLIENT_ID, url_for('auth.line_callback', _external=True, _scheme='https'))
 return redirect(line_auth_url)`

