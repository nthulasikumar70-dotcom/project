import java.util.*;

public class DataCleaning {

    public static void main(String[] args) {

        String[][] data = {
            {"Male", "22", "500", "1"},
            {"Female", "25", "600", "0"},
            {"Male", "", "450", "1"},
            {"Female", "30", "700", "1"},
            {"Male", "35", "550", "0"},
            {"Female", "28", "650", "1"},
            {"Male", "40", "800", "0"},
            {"Female", "20", "400", "1"},
            {"Male", "32", "750", "0"},
            {"Female", "26", "600", "1"}
        };

        System.out.println("DATA CLEANING");

        // Handle missing values
        for (int i = 0; i < data.length; i++) {
            if (data[i][1].isEmpty()) {
                data[i][1] = "28";
            }
        }

        System.out.println("Missing values handled.");

        // Convert text into numbers
        for (int i = 0; i < data.length; i++) {
            data[i][0] =
                data[i][0].equals("Male") ? "1" : "0";
        }

        System.out.println("Text converted into numbers.");

        // Scale numerical values using Min-Max scaling
        for (int col = 1; col <= 2; col++) {
            double min = Double.MAX_VALUE;
            double max = Double.MIN_VALUE;

            for (int i = 0; i < data.length; i++) {
                double value = Double.parseDouble(data[i][col]);
                min = Math.min(min, value);
                max = Math.max(max, value);
            }

            for (int i = 0; i < data.length; i++) {
                double value = Double.parseDouble(data[i][col]);
                double scaled = (value - min) / (max - min);
                data[i][col] = String.format("%.2f", scaled);
            }
        }

        System.out.println("Numerical values scaled.");

        // Split into 80% training and 20% testing
        int trainSize = (int)(data.length * 0.8);

        System.out.println("\nTraining Data: " + trainSize);
        System.out.println("Testing Data: " + (data.length - trainSize));

        System.out.println("\nCleaned Dataset:");

        for (String[] row : data) {
            System.out.println(Arrays.toString(row));
        }

        System.out.println("\nData cleaning completed!");
    }
}
