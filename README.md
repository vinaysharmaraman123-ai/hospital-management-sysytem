# hospital-management-sysytem
import java.sql.*;
import java.util.Scanner;

public class hospitalmanagementsystem {
    public static final String url = "jdbc:mysql://localhost:3306/hospital";
    private static final String username = "root";
    private static final String password = "Vinay@1211";

    public static void main(String[] args) {
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        }
        Scanner scanner = new Scanner(System.in);
        try {
            Connection connection = DriverManager.getConnection(url, username, password);
            Patient patient = new Patient(connection, scanner);
            Doctor doctor = new Doctor(connection ,scanner);
            while (true) {
                System.out.println("HOSPITAL MANAGEMENT SYSTEM");
                System.out.println("1. Add patients");
                System.out.println("2. view patients");
                System.out.println("3. view Doctors ");
                System.out.println("4. Book Appointment");
                System.out.println("5. EXIT ");
                System.out.println(" enter your choice ");
                int choice = scanner.nextInt();
                switch (choice) {
                    case 1:
                        // add patient
                        patient.addpatient();
                        System.out.println();
                        break;
                    case 2:
                        //view patient
                        patient.viewpatient();
                        System.out.println();
                        break;
                    case 3:
                        //view Doctors
                        doctor.viewdoctors();
                        System.out.println();
                        break;
                    case 4:
                        //Book Appointment
                        bookAppointment(patient, doctor,connection,scanner);
                          break;
                    case 5:
                        System.out.println(" THANK YOU !! FOR USING HOSPITAL MANAGEMENT SYSTEM!!");
                        return;
                    default:
                        System.out.println("Enter valid choice!!!");
                        break;
                }
            }

        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    public static void bookAppointment(Patient patient, Doctor doctor, Connection connection, Scanner scanner) {
        System.out.println(" Enter patient Id ");
        int patientId = scanner.nextInt();
        System.out.println("Enter Doctor Id ");
        int doctorsId = scanner.nextInt();
        System.out.println(" Enter appointment date (yyyy-mm-DD)");
        String appointmmentDate = scanner.next();
        if (patient.getPatientById(patientId) && doctor.getDoctorById(doctorsId)) {
            if(checkDoctoravailibility(doctorsId,appointmmentDate, connection)){
String appointmentQuerry="INSERT INTO appointments(patient_id,doctor_id,appointment_date)VALUES(?,?,?)";
try{ PreparedStatement preparedStatement=connection.prepareStatement(appointmentQuerry);
preparedStatement.setInt(1,patientId);
    preparedStatement.setInt(2,doctorsId);
            preparedStatement.setString(3,appointmmentDate);
            int rowsAffected=preparedStatement.executeUpdate();
            if (rowsAffected>0){
                System.out.println("appointment booked");
            }else System.out.println("failed to book appointment");
} catch (SQLException e) {
    e.printStackTrace();
}
            }else {
                System.out.println("doctor not available ");
            }
        } else{

            System.out.println("either patient or doctor doesn't exist");
        }
    }


    public static boolean checkDoctoravailibility( int doctor_Id,String appointmentDate,Connection connection) {
        String query = "SELECT COUNT(*) FROM appointments WHERE doctor_Id=? AND appointment_date=?";
        try {
            PreparedStatement preparedStatement = connection.prepareStatement(query);
            preparedStatement.setInt(1, doctor_Id);
            preparedStatement.setString(2, appointmentDate);
            ResultSet resultSet = preparedStatement.executeQuery();
            if (resultSet.next()) {
                int count = resultSet.getInt(1);
                if (count == 0) {
                    return true;
                } else return false;
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
        return false;
    }
}
