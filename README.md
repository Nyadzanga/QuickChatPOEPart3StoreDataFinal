/*
 * Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
 */

package com.mycompany.quickchatpoepart3storedatafinal;

import java.util.regex.Pattern;
import java.util.Scanner;
import java.util.ArrayList;
import java.util.Random;
import java.io.FileWriter;
import java.io.FileReader;
import java.io.BufferedReader;
import java.io.IOException;
import org.json.JSONObject;

public class QuickChatPOEPart3StoreDataFinal {

    public String username;
    public String password;
    public String firstName;
    public String lastName;
    public String cellNumber;

    public boolean checkUserName(String username) {
        return username.contains("_") && username.length() <= 5;
    }

    public boolean checkPasswordComplexity(String password) {
        boolean hasUpper = !password.equals(password.toLowerCase());
        boolean hasDigit = password.matches(".*\\d.*");
        boolean hasSpecial = password.matches(".*[!@#$%^&*()].*");
        return password.length() >= 8 && hasUpper && hasDigit && hasSpecial;
    }

    public boolean checkCellPhoneNumber(String cellNumber) {
        return Pattern.matches("^\\+27\\d{9}$", cellNumber);
    }

    public String registerUser(String username, String password,
            String firstName, String lastName, String cellNumber) {
        if (!checkUserName(username)) {
            return "Username is not correctly formatted; please ensure that your username contains an underscore and is no more than five characters in length.";
        }
        if (!checkPasswordComplexity(password)) {
            return "Password is not correctly formatted; please ensure that the password contains at least eight characters, a capital letter, a number, and a special character.";
        }
        if (!checkCellPhoneNumber(cellNumber)) {
            return "Cell phone number incorrectly formatted or does not contain international code.";
        }
        this.username = username;
        this.password = password;
        this.firstName = firstName;
        this.lastName = lastName;
        this.cellNumber = cellNumber;
        return "Registration successful!";
    }

    public boolean loginUser(String enteredUser, String enteredPass) {
        return enteredUser.equals(this.username) && enteredPass.equals(this.password);
    }

    public String returnLoginStatus(boolean isLoggedIn) {
        if (isLoggedIn) {
            return "Welcome " + firstName + " " + lastName +
                    ", it is great to see you again.";
        } else {
            return "Username or password incorrect, please try again.";
        }
    }

    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        QuickChatPOEPart3StoreDataFinal system =
                new QuickChatPOEPart3StoreDataFinal();

        Message.loadStoredMessagesFromJSON();
        Message.populateTestData();

        System.out.println("========= REGISTER =========");
        System.out.print("First Name: ");
        String fName = input.nextLine();
        System.out.print("Last Name: ");
        String lName = input.nextLine();
        System.out.print("Username: ");
        String user = input.nextLine();
        System.out.print("Password: ");
        String pass = input.nextLine();
        System.out.print("Cell (+27...): ");
        String cell = input.nextLine();

        String result = system.registerUser(user, pass, fName, lName, cell);
        System.out.println(result);

        if (result.equals("Registration successful!")) {
            System.out.println("\n========= LOGIN =========");
            System.out.print("Username: ");
            String loginUser = input.nextLine();
            System.out.print("Password: ");
            String loginPass = input.nextLine();
            boolean success = system.loginUser(loginUser, loginPass);
            System.out.println(system.returnLoginStatus(success));
            Message.loggedInFirstName = fName;

            if (success) {
                int choice;
                do {
                    System.out.println("\n========= QUICKCHAT MENU =========");
                    System.out.println("1) Send Message");
                    System.out.println("2) Show recently sent messages - Coming Soon");
                    System.out.println("3) Quit");
                    System.out.println("4) Stored Messages");
                    System.out.print("Enter choice: ");
                    choice = Integer.parseInt(input.nextLine());

                    switch (choice) {
                        case 1:
                            System.out.print("\nHow many messages would you like to send? ");
                            int numMessages = Integer.parseInt(input.nextLine());
                            for (int i = 1; i <= numMessages; i++) {
                                System.out.println("\n========= MESSAGE " + i + " =========");
                                System.out.print("Enter recipient cell number: ");
                                String recipient = input.nextLine();
                                System.out.print("Enter your message: ");
                                String text = input.nextLine();

                                String lengthResult = Message.checkMessageLength(text);
                                System.out.println(lengthResult);
                                if (!lengthResult.equals("Message ready to send.")) continue;

                                Message msg = new Message(i, recipient, text);
                                System.out.println(msg.checkRecipientCell());
                                if (msg.checkMessageID()) {
                                    System.out.println("Message ID generated successfully.");
                                } else {
                                    System.out.println("Invalid Message ID.");
                                }
                                System.out.println("Message Hash: " + msg.getMessageHash());
                                System.out.println(msg.sentMessage(input));
                            }
                            System.out.println(Message.printMessages());
                            System.out.println("Total messages sent: " + Message.returnTotalMessages());
                            break;
                        case 2:
                            System.out.println("Coming Soon.");
                            break;
                        case 3:
                            System.out.println("Exiting...");
                            break;
                        case 4:
                            Message.displayStoredMessagesMenu(input);
                            break;
                        default:
                            System.out.println("Invalid choice.");
                    }
                } while (choice != 3);
            }
        }
        input.close();
    }

    final static class Message {
        private final String messageID;
        private final int messageNumber;
        private final String recipientCell;
        private final String messageText;
        private String messageHash;

        private static final ArrayList<Message> sentMessages = new ArrayList<>();
        private static final ArrayList<Message> storedMessages = new ArrayList<>();
        private static final ArrayList<Message> disregardedMessages = new ArrayList<>();
        private static final ArrayList<String> messageHashes = new ArrayList<>();
        private static final ArrayList<String> messageIDs = new ArrayList<>();
        public static String loggedInFirstName = "Developer";
        private static int totalMessagesSent = 0;

        public Message(int messageNumber, String recipientCell, String messageText) {
            this.messageNumber = messageNumber;
            this.recipientCell = recipientCell;
            this.messageText = messageText;
            this.messageID = generateMessageID();
            this.messageHash = createMessageHash();
        }

        private String generateMessageID() {
            Random rand = new Random();
            long id = (long) (rand.nextDouble() * 9_000_000_000L) + 1_000_000_000L;
            return String.valueOf(id);
        }

        public boolean checkMessageID() {
            return messageID != null && messageID.length() == 10;
        }

        public String checkRecipientCell() {
            String cleaned = recipientCell.replaceAll("[\\s\\-]", "");
            if (cleaned.matches("^\\+27\\d{9}$")) {
                return "Cell phone number successfully captured.";
            }
            return "Cell phone number incorrectly formatted or does not contain international code.";
        }

        public String createMessageHash() {
            if (messageText == null || messageText.trim().isEmpty()) {
                return "";
            }
            String idPrefix = messageID.substring(0, 2);
            String[] words = messageText.trim().split("\\s+");
            String firstWord = words[0];
            String lastWord = words[words.length - 1].replaceAll("[^a-zA-Z0-9]", "");
            messageHash = (idPrefix + ":" + messageNumber + ":" + firstWord + lastWord).toUpperCase();
            return messageHash;
        }

        public String sentMessage(Scanner input) {
            System.out.println("\nWhat would you like to do?");
            System.out.println("1) Send Message");
            System.out.println("2) Disregard Message");
            System.out.println("3) Store Message");
            System.out.print("Enter choice: ");
            String choice = input.nextLine().trim();

            switch (choice) {
                case "1" -> {
                    sentMessages.add(this);
                    messageIDs.add(this.messageID);
                    messageHashes.add(this.messageHash);
                    totalMessagesSent++;
                    return "Message successfully sent.";
                }
                case "2" -> {
                    disregardedMessages.add(this);
                    messageIDs.add(this.messageID);
                    messageHashes.add(this.messageHash);
                    return "Press 0 to delete the message.";
                }
                case "3" -> {
                    storedMessages.add(this);
                    messageIDs.add(this.messageID);
                    messageHashes.add(this.messageHash);
                    storeMessage();
                    return "Message successfully stored.";
                }
                default -> {
                    return "Invalid option selected.";
                }
            }
        }

        public static String printMessages() {
            if (sentMessages.isEmpty()) {
                return "\nNo messages have been sent.";
            }
            StringBuilder sb = new StringBuilder();
            sb.append("\n========= ALL SENT MESSAGES =========\n");
            for (Message m : sentMessages) {
                sb.append("Message ID: ").append(m.messageID).append("\n");
                sb.append("Hash: ").append(m.messageHash).append("\n");
                sb.append("Recipient: ").append(m.recipientCell).append("\n");
                sb.append("Message: ").append(m.messageText).append("\n");
                sb.append("--------------------------\n");
            }
            return sb.toString();
        }

        public static int returnTotalMessages() {
            return totalMessagesSent;
        }

        public static String checkMessageLength(String message) {
            if (message.length() <= 250) {
                return "Message ready to send.";
            }
            int excess = message.length() - 250;
            return "Message exceeds 250 characters by " + excess + ", please reduce the size.";
        }

        // SAVES message to JSON file using org.json
        public void storeMessage() {
            JSONObject obj = new JSONObject();
            obj.put("messageID", messageID);
            obj.put("messageNumber", messageNumber);
            obj.put("recipientCell", recipientCell);
            obj.put("messageText", messageText);
            obj.put("messageHash", messageHash);

            try (FileWriter file = new FileWriter("storedMessages.json", true)) {
                file.write(obj.toString() + "\n");
                file.flush();
                System.out.println("Message saved to storedMessages.json");
            } catch (IOException e) {
                System.out.println("Error storing message: " + e.getMessage());
            }
        }

        // LOADS messages from JSON file using org.json
        public static void loadStoredMessagesFromJSON() {
            try (BufferedReader reader = new BufferedReader(
                    new FileReader("storedMessages.json"))) {
                String line;
                while ((line = reader.readLine()) != null) {
                    line = line.trim();
                    if (line.isEmpty()) continue;
                    JSONObject obj = new JSONObject(line);
                    int msgNum = obj.getInt("messageNumber");
                    String cell = obj.getString("recipientCell");
                    String text = obj.getString("messageText");
                    Message m = new Message(msgNum, cell, text);
                    storedMessages.add(m);
                    messageIDs.add(m.messageID);
                    messageHashes.add(m.messageHash);
                }
            } catch (IOException e) {
                System.out.println("No existing stored messages found.");
            }
        }

        public static void populateTestData() {
            addTestMessage("+27834557896", "Did you get the cake?", "Sent");
            addTestMessage("+27838884567", "Where are you? You are late! I have asked you to be on time.", "Stored");
            addTestMessage("+27834484567", "Yohoooo, I am at your gate.", "Disregard");
            addTestMessage("0838884567", "It is dinner time!", "Sent");
            addTestMessage("+27838884567", "Ok, I am leaving without you.", "Stored");
        }

        private static void addTestMessage(String recipient, String text, String flag) {
            Message m = new Message(
                    sentMessages.size() + storedMessages.size() + disregardedMessages.size() + 1,
                    recipient, text);
            messageIDs.add(m.messageID);
            messageHashes.add(m.messageHash);
            switch (flag) {
                case "Sent": sentMessages.add(m); break;
                case "Stored": storedMessages.add(m); break;
                case "Disregard": disregardedMessages.add(m); break;
            }
        }

        public static void displayStoredMessagesMenu(Scanner input) {
            int choice;
            do {
                System.out.println("\n=== STORED MESSAGES MENU ===");
                System.out.println("1. Display sender and recipient of all stored messages");
                System.out.println("2. Display the longest stored message");
                System.out.println("3. Search for message ID and display recipient + message");
                System.out.println("4. Search all messages for a particular recipient");
                System.out.println("5. Delete a message using message hash");
                System.out.println("6. Display report of all stored messages");
                System.out.println("0. Return to main menu");
                System.out.print("Enter choice: ");
                choice = input.nextInt();
                input.nextLine();
                switch (choice) {
                    case 1: displaySenderRecipient(); break;
                    case 2: System.out.println("Longest: " + getLongestStoredMessage()); break;
                    case 3: searchByMessageID(input); break;
                    case 4: searchByRecipient(input); break;
                    case 5: deleteByHash(input); break;
                    case 6: displayReport(); break;
                }
            } while (choice != 0);
        }

        private static void displaySenderRecipient() {
            System.out.println("\n--- Stored Messages ---");
            for (Message m : storedMessages) {
                System.out.println("Sender: " + loggedInFirstName);
                System.out.println("Recipient: " + m.recipientCell);
                System.out.println("Message: " + m.messageText);
                System.out.println("-------------------");
            }
        }

        public static String getLongestStoredMessage() {
            if (storedMessages.isEmpty()) return "No stored messages";
            String longest = storedMessages.get(0).messageText;
            for (Message m : storedMessages) {
                if (m.messageText.length() > longest.length()) longest = m.messageText;
            }
            return longest;
        }

        private static void searchByMessageID(Scanner input) {
            System.out.print("Enter Message ID: ");
            String id = input.nextLine();
            for (Message m : storedMessages) {
                if (m.messageID.equals(id)) {
                    System.out.println("Recipient: " + m.recipientCell);
                    System.out.println("Message: " + m.messageText);
                    return;
                }
            }
            System.out.println("Message ID not found");
        }

        private static void searchByRecipient(Scanner input) {
            System.out.print("Enter recipient number: ");
            String rec = input.nextLine();
            System.out.println("\nMessages for " + rec + ":");
            for (Message m : storedMessages) {
                if (m.recipientCell.equals(rec)) System.out.println(m.messageText);
            }
        }

        public static String deleteByHash(String hash) {
            for (int i = 0; i < storedMessages.size(); i++) {
                if (storedMessages.get(i).messageHash.equals(hash)) {
                    String deleted = storedMessages.get(i).messageText;
                    storedMessages.remove(i);
                    messageIDs.remove(i);
                    messageHashes.remove(i);
                    return "Message: \"" + deleted + "\" successfully deleted.";
                }
            }
            return "Message hash not found";
        }

        private static void deleteByHash(Scanner input) {
            System.out.print("Enter message hash to delete: ");
            String hash = input.nextLine();
            System.out.println(deleteByHash(hash));
        }

        private static void displayReport() {
            System.out.println("\n=== STORED MESSAGES REPORT ===");
            for (int i = 0; i < storedMessages.size(); i++) {
                Message m = storedMessages.get(i);
                System.out.println("Message Hash: " + messageHashes.get(i));
                System.out.println("Recipient: " + m.recipientCell);
                System.out.println("Message: " + m.messageText);
                System.out.println("-------------------");
            }
        }

        public String getMessageID() { return messageID; }
        public int getMessageNumber() { return messageNumber; }
        public String getRecipientCell() { return recipientCell; }
        public String getMessageText() { return messageText; }
        public String getMessageHash() { return messageHash; }
        public static ArrayList<Message> getSentMessages() { return sentMessages; }
    }
}
