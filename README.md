public class Main {

    public static void main(String[] args) {

        int sumOfTwo = add(3, 8);
        System.out.println(sumOfTwo);


        int sumOfFour = add(3, 8, 4, 9);
        System.out.println(sumOfFour);


        String morningMessage = morningGreeting("Toby Fox");
        System.out.println(morningMessage);


        String afternoonMessage = afternoonGreeting("Mac Miller");
        System.out.println(afternoonMessage);


        String tripledWord = triple("oohbaby");
        System.out.println(tripledWord);


        double halfEven = half(8);
        System.out.println(halfEven);

        double halfOdd = half(17);
        System.out.println(halfOdd);


        int roundedPositiveUp = roundPositiveValueToNearestInteger(8.5);
        System.out.println(roundedPositiveUp);

        int roundedPositiveDown = roundPositiveValueToNearestInteger(8.49);
        System.out.println(roundedPositiveDown);


        int roundedNegativeDown = roundNegativeValueToNearestInteger(-8.5);
        System.out.println(roundedNegativeDown);

        int roundedNegativeUp = roundNegativeValueToNearestInteger(-8.49);
        System.out.println(roundedNegativeUp);
    }


    public static int add(int firstNumber, int secondNumber) {
        return firstNumber + secondNumber;
    }


    public static int add(int firstNumber, int secondNumber, int thirdNumber, int fourthNumber) {
        return add(add(firstNumber, secondNumber), add(thirdNumber, fourthNumber));
    }


    public static String morningGreeting(String name) {
        return "早上好, " + name + "!";
    }


    public static String afternoonGreeting(String name) {
        return "下午好, " + name + "!";
    }


    public static String triple(String text) {
        return text + text + text;
    }


    public static double half(int number) {
        return number / 2.0;
    }

    public static int roundPositiveValueToNearestInteger(double positiveValue) {
        return (int) (positiveValue + 0.5);
    }

    public static int roundNegativeValueToNearestInteger(double negativeValue) {
        return (int) (negativeValue - 0.5);
    }
}
