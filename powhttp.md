# PowHTTP Setup (Windows + Chrome)

This guide covers installing PowHTTP, intercepting traffic with its built-in browser launcher or with your own Chrome, and using its inspection, filtering, replay, and compare features.

> **Note:** Installing PowHTTP's root certificate lets it decrypt your HTTPS traffic, so remove the certificate when you're done testing. Only intercept and replay traffic from apps and sites you're authorized to test.

## 1. Download and install

Download PowHTTP from [powhttp.com](https://powhttp.com/) and install it.

## 2. Log in

Log in to your existing account or create a new one.

<img width="781" height="589" alt="PowHTTP login screen" src="https://github.com/user-attachments/assets/49c3f026-2359-43cd-a514-ca0acb11f578" />

## 3. Quickest option: use the built-in browser launcher

PowHTTP can launch a browser that is already set up to send traffic through it, so you don't need to configure a proxy.

1. Add the path to your Chrome executable (or another browser you want to use).

   <img width="888" height="585" alt="Adding the Chrome executable path in PowHTTP" src="https://github.com/user-attachments/assets/b2ac5cec-b005-4517-aa1d-58898a340c78" />

2. Select Chrome (or whichever browser you set up) and spawn the browser.

   <img width="1270" height="334" alt="Spawning a browser from PowHTTP" src="https://github.com/user-attachments/assets/f8d6bfd0-ee44-4baf-8b8a-2088fd757320" />

3. Browse as usual. Because the proxy is built in, there's no downstream proxy to set up.

   <img width="1318" height="706" alt="Traffic captured from the PowHTTP-launched browser" src="https://github.com/user-attachments/assets/cb40c9b7-f8fd-4455-8f75-634502b4b594" />

If this is enough for you, skip to [Start recording](#6-start-recording-and-inspect-requests). To use your own browser, follow steps 4 and 5.

## 4. Use your own browser: install the root certificate

Go to **Settings → Root certificates** and save the root certificate to your machine.

<img width="805" height="339" alt="PowHTTP settings, Root certificates" src="https://github.com/user-attachments/assets/a376152b-86b7-4424-a772-8a17194430f6" />
<img width="404" height="372" alt="Saving the PowHTTP root certificate" src="https://github.com/user-attachments/assets/e7de1108-e294-4b58-bbc2-37e162acb83e" />

Then import it into Chrome (or whichever browser you want to intercept) so it trusts PowHTTP's certificates.

<img width="980" height="584" alt="Importing the certificate into Chrome" src="https://github.com/user-attachments/assets/ddb47402-c3c8-4b5a-8d31-08a51e9cba41" />

> On Windows you can also import it into the **Trusted Root Certification Authorities** store, as shown in the [Charles guide](./charles.md).

## 5. Use your own browser: route traffic through PowHTTP

Use either FoxyProxy or the system proxy, and set the host to `127.0.0.1` with the same port shown in PowHTTP.

<img width="371" height="346" alt="FoxyProxy configured with the PowHTTP port" src="https://github.com/user-attachments/assets/bcc2867c-9906-40b8-a1fe-11638381c786" />
<img width="429" height="220" alt="Proxy host and port settings" src="https://github.com/user-attachments/assets/adf864e6-4d7c-489d-9eae-7f96ee3a013b" />

## 6. Start recording and inspect requests

Click **Toggle recording** to start capturing traffic.

<img width="683" height="367" alt="PowHTTP toggle recording button" src="https://github.com/user-attachments/assets/f9b41da5-a9ad-48e5-92a7-e8478e427b97" />

Click any request to inspect its headers, TLS details, cookies, and more.

<img width="1296" height="635" alt="PowHTTP request details view" src="https://github.com/user-attachments/assets/b51a71da-4180-4b91-806f-8a7806b9c81b" />

## 7. Filter requests

Use the filter box to narrow down requests by a URL substring or an HTTP status code, similar to the Network tab in browser dev tools.

<img width="954" height="452" alt="Filtering requests in PowHTTP" src="https://github.com/user-attachments/assets/157fd001-30c4-4fa1-9c0c-f8e43e41c5e2" />

## 8. Replay and modify requests

Right-click any request to open it in the **Composer**, where you can alter cookies or headers and resend it. Results depend on the site, so yours may differ.

**Example 1: remove the cookie.** I removed the cookie from a request to the site I tested, and it returned a `429` status code.

<img width="764" height="186" alt="Opening a request in the Composer" src="https://github.com/user-attachments/assets/c4463542-c3b5-4dcf-bead-89363a1ad2d2" />
<img width="941" height="608" alt="Replayed request without the cookie returning 429" src="https://github.com/user-attachments/assets/dd08d238-6bd0-4ed8-857d-f02ef4c678af" />

**Example 2: remove the `sec-*` headers and `User-Agent`.** The same request returned a `403` status code.

<img width="900" height="458" alt="Replayed request without sec headers and User-Agent returning 403" src="https://github.com/user-attachments/assets/545773d0-51d0-41fb-aa9d-6ada9484ec4d" />

## 9. Compare two requests

Right-click a request and set it as **Entry A**, then right-click another and set it as **Entry B**. PowHTTP shows the differences between them, including the values I intentionally removed.

<img width="950" height="683" alt="Selecting Entry A and Entry B to compare" src="https://github.com/user-attachments/assets/8c6d787f-b942-4522-845f-6e36d7fd67a7" />
<img width="920" height="330" alt="Comparison view showing the missing values" src="https://github.com/user-attachments/assets/f0ee0efa-c15b-4a57-a41a-55e0f0d7320a" />

## Done 🎉

You can now capture, inspect, filter, replay, and compare requests with PowHTTP.

> 📚 For more info, refer to the [official PowHTTP documentation](https://powhttp.com/), or open an issue / tag me [@rajputpriyankaa](https://github.com/rajputpriyankaa).
