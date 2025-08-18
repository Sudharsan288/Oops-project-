import java.util.Scanner;

public class RoomBookingSystem {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int[] roomStatus = new int[5]; // 0 = Available, 1 = Booked
        String[] customerName = new String[5];
        String[] customerContact = new String[5];

        int choice;
        do {
            System.out.println("\n--- Room Booking System ---");
            System.out.println("1. Book Room");
            System.out.println("2. Cancel Booking");
            System.out.println("3. View Room Details");
            System.out.println("4. Exit");
            System.out.print("Enter choice: ");
            choice = sc.nextInt();

            switch (choice) {
                case 1:
                    System.out.print("Enter room number (1-5): ");
                    int roomNum = sc.nextInt();
                    sc.nextLine(); // clear buffer
                    if (roomStatus[roomNum - 1] == 0) {
                        System.out.print("Enter customer name: ");
                        customerName[roomNum - 1] = sc.nextLine();
                        System.out.print("Enter contact: ");
                        customerContact[roomNum - 1] = sc.nextLine();
                        roomStatus[roomNum - 1] = 1;
                        System.out.println("Room booked successfully!");
                    } else {
                        System.out.println("Room already booked.");
                    }
                    break;

                case 2:
                    System.out.print("Enter room number to cancel (1-5): ");
                    roomNum = sc.nextInt();
                    if (roomStatus[roomNum - 1] == 1) {
                        roomStatus[roomNum - 1] = 0;
                        customerName[roomNum - 1] = null;
                        customerContact[roomNum - 1] = null;
                        System.out.println("Booking cancelled.");
                    } else {
                        System.out.println("Room is not booked.");
                    }
                    break;

                case 3:
                    for (int i = 0; i < 5; i++) {
                        System.out.println("Room " + (i + 1) + ": " + 
                            (roomStatus[i] == 0 ? "Available" : "Booked"));
                        if (roomStatus[i] == 1) {
                            System.out.println("   Customer: " + customerName[i]);
                            System.out.println("   Contact: " + customerContact[i]);
                        }
                    }
                    break;

                case 4:
                    System.out.println("Exiting...");
                    break;

                default:
                    System.out.println("Invalid choice.");
            }
        } while (choice != 4);

        sc.close();
    }
}
