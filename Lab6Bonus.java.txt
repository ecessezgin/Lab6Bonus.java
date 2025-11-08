import java.util.Random;
public class Lab6Bonus {
    public static void main(String[] args) {
        Random rand = new Random();
        int students = 5;
        int quizzes =4;
        int[][] scores = new int[students][quizzes];
        for(int i = 0; i < students; i++) {
            for(int j = 0; j < quizzes; j++) {
                scores[i][j] = rand.nextInt(100);
            }
        }
        System.out.println("Scores table:");
        for(int i = 0; i < students; i++) {
            for(int j = 0; j < quizzes; j++) {
                System.out.printf("%4d", scores[i][j]);
            }
            System.out.println();
        }
        System.out.println("Averages:");
        for(int i = 0; i < students; i++) {
            double sum = 0;
            for(int j = 0; j < quizzes; j++) {
                sum += scores[i][j];
            }
            System.out.println("Average for student " + i + ": " + sum/quizzes);
        }
        int max = -1;
        int beststudent = -1;
        int bestquiz = -1;
        for(int i = 0; i < students; i++) {
            for(int j = 0; j < quizzes; j++) {
                if(scores[i][j] > max) {
                    max = scores[i][j];
                }else if(scores[i][j] > beststudent && scores[i][j] > bestquiz) {
                    beststudent = i;
                    bestquiz = j;
                }
            }
        }
        System.out.println("Best student : " + beststudent);
        System.out.println("Best quiz : " + bestquiz);
        System.out.println("Highest score : " + max);
    }
}
