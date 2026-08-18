import random
import string

class Message_dec_enc():
    def message_encrypt(self):
        key_length=int(input("type you size choise : "))
        print()
        private_key="".join(random.choice(string.ascii_letters + string.digits + string.punctuation) for i in range(key_length))
        prv_genkey="".join(random.choice(string.ascii_letters + string.digits + string.punctuation) for i in range(key_length))
        gen_public_key=prv_genkey
        print("private_key : ")
        print()
        print(private_key)
        print()
        Xor=[]
        Yor=[]
        prv=[]
        for i in range(len(private_key)):
            Xor.append(ord(private_key[i]))
        for j in range(len(gen_public_key)):
            Yor.append(ord(gen_public_key[j]))
        for a in range(len(Xor)):
            prv.append(chr(Xor[a]+Yor[a]))
            ec="".join(prv)
        print("public-key is : ")
        print()
        print(ec)
        print()
        x=input("type your message you want to encrypt : ")
        y=ec
        zor=[]
        org=[]
        for i in range(len(ec)):
            zor.append(ord(ec[i]))
        for a in range(len(zor)):
	        org.append(chr(abs(zor[a]-Yor[a])))
        e="".join(org)
        print()
        Xor=[]
        Yor=[]
        enc=[]
        for i in range(len(x)):
            Xor.append(ord(x[i]))
        for j in range(len(e)):
            Yor.append(ord(e[j]))
        for a in range(len(Xor)):
            enc.append(chr((Xor[a] + Yor[a])))
        encrypted_text="".join(enc)
        print("ecrypted message is :")
        print()
        print(encrypted_text)
        print()
    def message_decrypt(self):
        x=input("type your message you want to decrypt : ")
        y=input("enter a private key : ")
        print()
        v = int("".join(random.choice(string.digits) for i in range(8)))
        print(v)
        print()
        Z = int(input("verify-key :"))
        if Z==v:
          Xor=[]
          Yor=[]
          dec=[]
          for i in range(len(x)):
            Xor.append(ord(x[i]))
          for j in range(len(y)):
            Yor.append(ord(y[j]))
          for a in range(len(Xor)):
            dec.append(chr((Xor[a] - Yor[a])))
            decrypted_text="".join(dec)
          print()
          print("correct ; get your decrypted message :",decrypted_text)
        else:
          print()
          print("incorrect , Shutdown the programm")
Cryptography=Message_dec_enc()

while True:
    print("\n===== Cryptography Application =====")
    print("0. Exit")
    print("1. Encrypt Message")
    print("2. Decrypt Message")

    choice = input("Choose an option: ")

    if  choice == "1":
        Cryptography.message_encrypt()
    elif choice == "2":
        Cryptography.message_decrypt()
    elif choice == "0":
        print("Exiting application...")
        break
    else:
        print("Invalid choice. Please try again.")