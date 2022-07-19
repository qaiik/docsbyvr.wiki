This section is for advanced users.

It mainly deals with programming, and other advanced concepts not seen or accessible directly on the Betastar website.


***

# Requirements
Put this at the top of your NodeJS file if running in Node.

```js
const fetch = (...args) => import('node-fetch').then(({default: fetch}) => fetch(...args)); // Top of file

const headers = {
            "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;text/plain;q=0.9",
            "Sec-Fetch-User": "?1",
            "Sec-Ch-Ua": '".Not/A)Brand";v="99", "Google Chrome";v="83", "Chromium";v="83"',
            "Sec-Ch-Ua-Platform": '"Windows"',
            "Sec-Ch-Ua-Arch": '"x86"',
            "Sec-Ch-Ua-Full-Version": "83.0.4103.116",
            "Sec-Ch-Ua-Mobile": "?0",
            "Upgrade-Insecure-Requests": 1,
            "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/83.0.4103.116 Safari/537.36",
            "Content-Type": "application/x-www-form-urlencoded",
            "Accept": "text/plain",
            "dnt": "1",
            "X-Requested-With": "XMLHttpRequest",
            "X-Real-IP": ":fff:1237.0.0.0.0.0.12.23.1",
            "X-Forwarded-For": ":fff:1237.0.0.0.0.0.09.56.1",
            "X-Client-IP": ":fff:1247.0.0.0.0.0.17.92.1",
            "X-Forwarded": ":fff:1247.0.0.0.0.0.54.59.1",
            "cf-connecting-ip": ":fff:1257.0.0.0.0.0.45.76.1"
}

const cookie = (cookies) => {
    let obj = {};

    cookies.split('; ').map((item) => {
        obj[item.split('=')[0]] = item.split('=')[1]
    });
    
    Object.keys(obj).forEach(key => obj[key] === undefined || obj[key] === "" ? delete obj[key] : {});
    
    return obj;
}

let SessionID = "";
```

## Information
Users are authenticated via a PHPSESSID cookie, which is given every login or registration.  
Every API request can be authenticated using the PHPSESSID cookie.

**Socket connections MUST be authenticated with the PHPSESSID cookie**

## Registration

Send a POST request to ```https://betastar.org/api/register```, with the data:
```username=(username)&password=(password in base64 encoding)```

A simple function in NodeJS has been done for you:

```js

async function betastarLogin(username, password) {
    const response = await fetch('https://betastar.org/api/register', {
        method: 'POST', 
        body: `username=${username}&password=${Buffer.from(password).toString('base64')}`,
        headers: headers
    });

    const session = cookie(response.headers.raw()['set-cookie'])['PHPSESSID'];

    SessionID = session;
    
    return session;
}

```