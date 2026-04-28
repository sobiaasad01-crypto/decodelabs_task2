# decodelabs_task2
# Caesar Cipher - Encryption & Decryption
# Project 2: Basic Encryption & Decryption
# DecodeLabs Industrial Training Kit

def encrypt(text, shift):
    """
    Encrypts the given text using Caesar Cipher with the specified shift.
    Preserves spaces, punctuation, and case.
    """
    result = ""
    
    for char in text:
        if char.isupper():
            # Encrypt uppercase letters
            result += chr((ord(char) - 65 + shift) % 26 + 65)
        elif char.islower():
            # Encrypt lowercase letters
            result += chr((ord(char) - 97 + shift) % 26 + 97)
        else:
            # Keep spaces, punctuation, numbers unchanged
            result += char
    
    return result


def decrypt(text, shift):
    """
    Decrypts the given text using Caesar Cipher with the specified shift.
    Decryption is just encryption with negative shift.
    """
    result = ""
    
    for char in text:
        if char.isupper():
            # Decrypt uppercase letters
            result += chr((ord(char) - 65 - shift) % 26 + 65)
        elif char.islower():
            # Decrypt lowercase letters
            result += chr((ord(char) - 97 - shift) % 26 + 97)
        else:
            # Keep spaces, punctuation, numbers unchanged
            result += char
    
    return result


def brute_force_decrypt(ciphertext):
    """
    Demonstrates the weakness of Caesar Cipher by trying all 25 possible shifts.
    """
    print("\n" + "=" * 50)
    print("BRUTE FORCE DECRYPTION ATTEMPT")
    print("(Showing weakness of Caesar Cipher - only 25 possible keys)")
    print("=" * 50)
    
    for shift in range(1, 26):
        possible_plaintext = ""
        for char in ciphertext:
            if char.isupper():
                possible_plaintext += chr((ord(char) - 65 - shift) % 26 + 65)
            elif char.islower():
                possible_plaintext += chr((ord(char) - 97 - shift) % 26 + 97)
            else:
                possible_plaintext += char
        print(f"Shift {shift:2}: {possible_plaintext}")
    
    print("=" * 50)


def main():
    """
    Main function to run the Caesar Cipher program.
    Implements the IPO Cycle: Input → Process → Output
    """
    print("=" * 50)
    print("    DECODELABS - CAESAR CIPHER TOOL")
    print("    Project 2: Basic Encryption & Decryption")
    print("=" * 50)
    
    while True:
        print("\n--- MENU ---")
        print("1. Encrypt a message")
        print("2. Decrypt a message")
        print("3. Brute Force Decrypt (Demonstrate weakness)")
        print("4. Exit")
        
        choice = input("\nEnter your choice (1-4): ").strip()
        
        if choice == '1':
            # INPUT: Get message and shift from user
            message = input("\nEnter the message to encrypt: ")
            
            # Allow user to choose their own shift key (1-25)
            while True:
                try:
                    shift = int(input("Enter shift key (1-25): "))
                    if 1 <= shift <= 25:
                        break
                    else:
                        print("Shift must be between 1 and 25. Try again.")
                except ValueError:
                    print("Please enter a valid number.")
            
            # PROCESS: Encrypt the message
            encrypted_message = encrypt(message, shift)
            
            # OUTPUT: Display encrypted result
            print("\n" + "-" * 40)
            print("ENCRYPTION RESULT")
            print("-" * 40)
            print(f"Original:  {message}")
            print(f"Shift Key: {shift}")
            print(f"Encrypted: {encrypted_message}")
            print("-" * 40)
            
        elif choice == '2':
            # INPUT: Get ciphertext and shift from user
            message = input("\nEnter the message to decrypt: ")
            
            while True:
                try:
                    shift = int(input("Enter shift key (1-25): "))
                    if 1 <= shift <= 25:
                        break
                    else:
                        print("Shift must be between 1 and 25. Try again.")
                except ValueError:
                    print("Please enter a valid number.")
            
            # PROCESS: Decrypt the message
            decrypted_message = decrypt(message, shift)
            
            # OUTPUT: Display decrypted result
            print("\n" + "-" * 40)
            print("DECRYPTION RESULT")
            print("-" * 40)
            print(f"Ciphertext: {message}")
            print(f"Shift Key:   {shift}")
            print(f"Decrypted:   {decrypted_message}")
            print("-" * 40)
            
        elif choice == '3':
            # INPUT: Get ciphertext
            ciphertext = input("\nEnter the encrypted message to brute force: ")
            
            # PROCESS & OUTPUT: Try all possible shifts
            brute_force_decrypt(ciphertext)
            
        elif choice == '4':
            print("\nThank you for using DecodeLabs Caesar Cipher Tool!")
            print("Your journey to becoming a cybersecurity expert continues...")
            break
            
        else:
            print("Invalid choice. Please select 1, 2, 3, or 4.")


# Demonstration function to show all requirements are met
def demonstrate_project():
    """
    Complete demonstration of Project 2 requirements:
    - Encrypt user text using Caesar cipher
    - Decrypt the encrypted text
    - Display both encrypted and decrypted output
    - Handle edge cases (spaces, punctuation)
    - Allow user to choose shift key
    """
    print("\n" + "=" * 60)
    print("PROJECT 2 DEMONSTRATION - ALL REQUIREMENTS MET")
    print("=" * 60)
    
    # Test case with spaces, punctuation, and mixed case
    original = "Hello, World! This is DecodeLabs Project 2."
    shift = 7
    
    print(f"\nOriginal Text:   {original}")
    print(f"Shift Key:       {shift}")
    
    # Encrypt
    encrypted = encrypt(original, shift)
    print(f"\nEncrypted Text:  {encrypted}")
    
    # Decrypt
    decrypted = decrypt(encrypted, shift)
    print(f"Decrypted Text:  {decrypted}")
    
    # Verify
    if original == decrypted:
        print("\n✓ VERIFICATION: Original matches decrypted!")
    else:
        print("\n✗ VERIFICATION FAILED")
    
    # Show edge case handling
    print("\n" + "-" * 40)
    print("EDGE CASE HANDLING")
    print("-" * 40)
    edge_cases = "Hello!!! 123 #$%"
    print(f"Original:  {edge_cases}")
    print(f"Encrypted: {encrypt(edge_cases, 5)}")
    print(f"Decrypted: {decrypt(encrypt(edge_cases, 5), 5)}")
    print("✓ Spaces, punctuation, and numbers remain unchanged")
    
    print("\n" + "=" * 60)


if __name__ == "__main__":
    # First run the demonstration to prove all requirements are met
    demonstrate_project()
    
    # Then launch the interactive tool
    main()
