import java.util.Scanner;
public class PasswordChecker {
    public static void main(String[] args)
    {
        Scanner sc = new Scanner(System.in);

        System.out.println("\n\n~+~+~+ PASSWORD CHECKER +~+~+~\n\n");
        System.out.println("# Password must be atleast 8 characters long.");
        System.out.println("# Password must contain Uppercase Letter.");
        System.out.println("# Password must contain Lowercase Letter.");
        System.out.println("# Password must contain Numbers.");
        System.out.println("# Password must contain Special Characters(!, @, #, $, %, ^, &, *).\n\n");

        System.out.println("Enter Password: \n");
        String password = sc.next();

        
        boolean hasUpper = false;
        boolean hasLower = false;
        boolean hasDigit = false;
        boolean hasSpecial = false;

        for(int i = 0; i < password.length(); i++){
            char ch = password.charAt(i);

            if (ch >= 'A' && ch <= 'Z')
            {
                hasUpper = true;
            } else if (ch >= 'a' && ch <= 'z')
            {
                hasLower = true;
            } else if (ch >= '0' && ch <= '9')
            {
                hasDigit = true;
            } else {
                hasSpecial = true;
            }
        }

        boolean isValid = true;
        System.out.println("\n--- Validation Result ---\n");

        if (password.length() < 8 )
        {
            System.out.println("REJECTED: Password must be atleast 8 characters long.\n");
            isValid = false;
        }


        if (hasUpper == false) 
        {
            System.out.println("REJECTED: Missing upper case letter.\n");
            isValid = false;
        }
        if (hasLower == false)
        {
            System.out.println("REJECTED: Missing lower case letter.\n");
            isValid = false;
        }
        if (hasDigit == false)
        {
            System.out.println("REJECTED: Missing a digit.\n");
            isValid = false;
        }
        if (hasSpecial == false)
        {
            System.out.println("REJECTED: Missing a special character.\n");
            isValid = false;
        }

        if (isValid == true)
        {
            System.out.println("Password is correct and accepted!\n\n\n\n");

        }
    }
}
