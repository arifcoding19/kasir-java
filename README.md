# game tebak angka
Game Tebak Angka berbasis Java di mana pemain harus menebak angka acak 1–100. Program memberikan petunjuk apakah tebakan terlalu besar atau kecil. Project ini melatih logika dasar, penggunaan Random, percabangan, dan looping dalam aplikasi console sederhana.

       import java.util.Random;
       import java.util.Scanner;

    public class TebakAngka {
    public static void main(String[] args) {
        Random random = new Random();
        Scanner input = new Scanner(System.in);

        int angkaBenar = random.nextInt(100) + 1;
        int tebakan = 0;

        while (tebakan != angkaBenar) {
            System.out.print("Tebak angka 1-100: ");
            tebakan = input.nextInt();

            if (tebakan > angkaBenar) {
                System.out.println("Terlalu besar!");
            } else if (tebakan < angkaBenar) {
                System.out.println("Terlalu kecil!");
            } else {
                System.out.println("Selamat! Kamu benar!");
            }
        }
    }
}
