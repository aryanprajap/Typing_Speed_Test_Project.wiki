Welcome to the Typing_Speed_Test_Project wiki!
import java.time.Duration;
import java.time.Instant;
import java.util.Random;
import java.util.Scanner;

public class TypingSpeedTest {
    private static final String[] SAMPLE_TEXTS = {
        "The quick brown fox jumps over the lazy dog.",
        "Programming is the art of telling another human what one wants the computer to do.",
        "Java is a high-level, class-based, object-oriented programming language.",
        "Practice makes perfect, and with typing, regular practice leads to significant improvements.",
        "The best way to predict the future is to invent it.",
        "Simplicity is the ultimate sophistication in both design and code."
    };

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        Random random = new Random();

        System.out.println("===== TYPING SPEED TEST =====");
        System.out.println("This test will measure your typing speed and accuracy.");
        System.out.println("Type the following text as quickly and accurately as possible.");
        System.out.println("Press Enter when you're ready to start...");
        scanner.nextLine();

        // Select a random text from the sample texts
        String textToType = SAMPLE_TEXTS[random.nextInt(SAMPLE_TEXTS.length)];
        
        System.out.println("\n" + textToType);
        System.out.println("\n--- START TYPING NOW ---");
        
        // Record start time
        Instant startTime = Instant.now();
        
        // Get user input
        String userInput = scanner.nextLine();
        
        // Record end time
        Instant endTime = Instant.now();
        
        // Calculate time taken in seconds
        double timeInSeconds = Duration.between(startTime, endTime).toMillis() / 1000.0;
        
        // Calculate typing speed and accuracy
        int wordCount = countWords(textToType);
        double wpm = calculateWPM(wordCount, timeInSeconds);
        double accuracy = calculateAccuracy(textToType, userInput);
        
        // Display results
        System.out.println("\n===== RESULTS =====");
        System.out.println("Time taken: " + String.format("%.2f", timeInSeconds) + " seconds");
        System.out.println("Words per minute (WPM): " + String.format("%.2f", wpm));
        System.out.println("Accuracy: " + String.format("%.2f", accuracy) + "%");
        
        // Provide feedback based on performance
        provideFeedback(wpm, accuracy);
        
        scanner.close();
    }
    
    private static int countWords(String text) {
        return text.split("\\s+").length;
    }
    
    private static double calculateWPM(int wordCount, double timeInSeconds) {
        // WPM = (number of words / time in minutes)
        return (wordCount / (timeInSeconds / 60.0));
    }
    
    private static double calculateAccuracy(String original, String typed) {
        if (original.isEmpty() || typed.isEmpty()) {
            return 0.0;
        }
        
        int correctChars = 0;
        int minLength = Math.min(original.length(), typed.length());
        
        for (int i = 0; i < minLength; i++) {
            if (original.charAt(i) == typed.charAt(i)) {
                correctChars++;
            }
        }
        
        // Calculate accuracy as percentage of correct characters
        return (double) correctChars / original.length() * 100.0;
    }
    
    private static void provideFeedback(double wpm, double accuracy) {
        System.out.println("\n----- FEEDBACK -----");
        
        // WPM feedback
        if (wpm < 30) {
            System.out.println("Speed: You're still developing your typing skills. Keep practicing!");
        } else if (wpm < 50) {
            System.out.println("Speed: You have average typing speed. Regular practice will help improve!");
        } else if (wpm < 70) {
            System.out.println("Speed: Good typing speed! You're above average.");
        } else {
            System.out.println("Speed: Excellent typing speed! You're a fast typist.");
        }
        
        // Accuracy feedback
        if (accuracy < 80) {
            System.out.println("Accuracy: Focus on accuracy over speed. Slow down if needed.");
        } else if (accuracy < 95) {
            System.out.println("Accuracy: Good accuracy. Keep working on precision.");
        } else {
            System.out.println("Accuracy: Excellent accuracy! You're very precise.");
        }
        
        System.out.println("\nTry again to improve your score!");
    }
}