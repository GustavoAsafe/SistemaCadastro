    import java.util.Scanner;
    import java.util.regex.Pattern;
    import java.util.regex.Matcher;

    public class Main {
        public static void main(String[] args) {
            Scanner sc = new Scanner(System.in);

            System.out.println("Digite se Nome:");
                String nome = sc.nextLine();

            System.out.println("Digite seu E-mail:");
                String email = sc.nextLine();

            System.out.println("Digite seu CPF:");
                String cpf = sc.nextLine();
                

            System.out.println("=== INFO DO USER ===");
            System.out.println("Nome: " + nome);
            System.out.println("E-mail: " + email);
            System.out.println("CPF: " + cpf);




            if(validarEmail(email)){
                System.out.println(" ");

            } else {
                System.out.println("Email invalido... ACESSO NEGADO");

            }

            sc.close();


        }

            public static boolean validarEmail(String email) {

                String regex = "^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}$";

                Pattern pattern = Pattern.compile(regex);
                Matcher matcher = pattern.matcher(email);
                return matcher.matches();
            }
        }
