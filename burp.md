# Burp Suite Setup (Community Edition, Windows + Chrome)

This guide covers installing Burp Suite, intercepting traffic with Burp's built-in browser (the quickest route) or with your own Chrome, and viewing requests and responses.

> **Note:** Burp's Community Edition is free but has limits compared to Professional (for example, no automated scanner). Check PortSwigger's current comparison page for specifics. Installing Burp's CA certificate lets it decrypt your HTTPS traffic, so remove the certificate when you're done testing. Only intercept traffic from apps and sites you're authorized to test.

## 1. Download Burp Suite

Go to the [Burp downloads page](https://portswigger.net/burp/downloads) and download the **Community Edition** for your OS.

## 2. Start Burp

After installing, open Burp. On the startup screens, choose **Temporary project**, click **Next**, select **Use Burp defaults**, then click **Start Burp**.

<img width="1360" height="713" alt="Burp Suite startup screen" src="https://github.com/user-attachments/assets/64e6c47b-5ed5-4594-a698-4a8f241e4920" />

## 3. Quickest option: use Burp's built-in browser

Burp ships with its own browser that is already configured with Burp's proxy and certificate, so you don't need any extra setup. Go to **Proxy → Intercept** and click **Open browser**.

<img width="1334" height="643" alt="Burp built-in browser" src="https://github.com/user-attachments/assets/1928aa60-e828-4d51-900d-3d0f76965044" />

If this is enough for you, skip ahead to [Intercept and view traffic](#6-intercept-and-view-traffic). To use your own Chrome instead, follow steps 4 and 5.

## 4. Use your own Chrome: install Burp's CA certificate

### 4.1 Open the proxy settings

Go to **Proxy → Proxy settings**. The listener runs on `127.0.0.1:8080` by default; note the host and port shown here, since you'll need them later.

<img width="1282" height="620" alt="Burp Proxy settings tab" src="https://github.com/user-attachments/assets/8c112273-c7e7-46d4-b3af-8c8820a274b8" />

### 4.2 Export the CA certificate

Click **Import / export CA certificate**, choose **Export → Certificate in DER format**, and save the file somewhere you can find it. This is what makes Chrome trust Burp's certificates so it can intercept HTTPS.

<img width="465" height="407" alt="Burp Import/export CA certificate dialog" src="https://github.com/user-attachments/assets/179e280a-1b1c-47fa-ae33-0a63c228e73a" />

### 4.3 Import the certificate into Chrome

Open `chrome://certificate-manager/localcerts/usercerts` and import the saved certificate.

<img width="730" height="303" alt="Chrome certificate manager with Burp certificate imported" src="https://github.com/user-attachments/assets/df9fbff8-8363-4fae-913d-c4c795ca0403" />

## 5. Use your own Chrome: route traffic through Burp

Pick one of the two options.

### Option A: FoxyProxy extension (what I use, more convenient)

Install the FoxyProxy extension and add a proxy with type **HTTP**, host `127.0.0.1`, and port `8080` (use whatever your Burp listener shows). Enable it, and Chrome's traffic will go through Burp.

<img width="355" height="379" alt="FoxyProxy configured with the Burp proxy address" src="https://github.com/user-attachments/assets/c4b23ce1-2ac6-4964-8924-aed3a92e03ba" />

### Option B: Chrome's proxy settings

Set the same host and port directly in Chrome's proxy settings. On Windows this changes the system-wide proxy, so remember to turn it off afterwards.

## 6. Intercept and view traffic

Open a site (for example `https://books.toscrape.com/`) in Burp's browser or in your proxied Chrome. You should now see the requests in Burp and can inspect the request, response, headers, cookies, and more.

<img width="1326" height="647" alt="Burp showing intercepted requests" src="https://github.com/user-attachments/assets/ae2da25f-1060-42da-943c-03b3bfe27e77" />

### Using Intercept

Go to **Proxy → Intercept** and turn intercept on. While it's on, Burp holds each request so you can inspect or edit it before it's sent. Click **Forward** to release each request (or **Forward all** if your version shows it) to let the page load.

<img width="1297" height="641" alt="Burp Intercept turned on" src="https://github.com/user-attachments/assets/3bf9d482-74f4-402d-b5b6-86617e1b4946" />

<img width="1307" height="648" alt="Forwarding intercepted requests in Burp" src="https://github.com/user-attachments/assets/93c954ae-ea2c-46f1-bee4-9cbb9e486871" />

### HTTP history

The **HTTP history** tab records all traffic, whether or not intercept is on. Click any entry to see its request and response.

<img width="1316" height="646" alt="Burp HTTP history tab showing a response" src="https://github.com/user-attachments/assets/cb58b59d-7867-49db-a4af-c8cd3a90eb7c" />

## Done 🎉

You can now intercept, inspect, and replay requests with Burp.

> 📚 For more info, refer to the [official Burp documentation](https://portswigger.net/burp/documentation/desktop/getting-started), or open an issue / tag me [@rajputpriyankaa](https://github.com/rajputpriyankaa).
