# 👨🏻‍💻 A Step-By-Step how to get your credential for SDK ✨

### 1️⃣ First - Sign in

Please sign in to the merchant portal first. 
* https://sb-merchant.revenuemonster.my/ (Sandbox) 
* https://merchant.revenuemonster.my/    (Production)

### 2️⃣ Second - Create Application

After sign in look the navigation bar on the left, under `Developer` there is a option name `Application` 

<img width="200" alt="image" src="https://user-images.githubusercontent.com/56662976/196887631-f1e3a9cd-c2bb-4954-a7e9-b7932b08baf2.png">

Press the `New App` button locate at the top right corner.

<img width="800" alt="image" src="https://user-images.githubusercontent.com/56662976/196915429-6ed354ae-8acf-437e-acaf-84083006504c.png">

Label & Save it.

<img width="450" alt="image" src="https://user-images.githubusercontent.com/56662976/196918544-7aac1a6e-f8e1-4992-acc8-c4e6c3c0bf7b.png">

### 3️⃣ Third - Setting up

And you will able to get you Client ID & Secret, remember to enable your application by press the toggle button on the top right corner.

<img width="900" alt="image" src="https://user-images.githubusercontent.com/56662976/196918656-4837cb63-ac33-4e86-91a2-3b4e2f9541ee.png">

### 4️⃣ Forth - Generate RSA Key

And scroll the webpage down to bottom at the section `RSA Key` press `Generate` button.

<img width="900" alt="image" src="https://user-images.githubusercontent.com/56662976/196919985-95700f69-a53b-48c1-a48a-e5e2b043d022.png">

### 5️⃣ Fifth - SAVE IT 😶 

You will get your `Private Key` but before that copy `Public Key` and scroll up ⬆️ and paste it to the `Client public key` textbox and save it.

<img width="543" alt="image" src="https://user-images.githubusercontent.com/56662976/196920740-19fb3639-96f8-4d6f-9fee-21cf10b3dbc5.png">

### 🎉 Finally 🎉

And here you are.

```kotlin

val config = Config(
     clientID = "",
     clientSecret = "",
     privateKey = "",
     sandbox = true
)

val auth = RevenueMonsterAuth(config).getAccessToken()
val sdk = RevenueMonsterSDK(auth)


```





