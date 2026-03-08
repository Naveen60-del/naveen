# naveen
import java.util.*;

public class ChatBotEngine {

    private HashMap<String, String> knowledgeBase;

    public ChatBotEngine() {
        knowledgeBase = new HashMap<>();
        loadKnowledgeBase();
    }

    private void loadKnowledgeBase() {
        // Rule-based training
        knowledgeBase.put("hi", "Hello! How can I help you?");
        knowledgeBase.put("hello", "Hi there! What can I do for you?");
        knowledgeBase.put("what is your name", "I'm ChatBuddy, your virtual assistant.");
        knowledgeBase.put("how are you", "I'm just a program, but I'm doing great!");
        knowledgeBase.put("bye", "Goodbye! Have a nice day.");
        knowledgeBase.put("thank you", "You're welcome!");
    }

    public String getResponse(String userInput) {
        userInput = userInput.toLowerCase().trim();

        for (String key : knowledgeBase.keySet()) {
            if (userInput.contains(key)) {
                return knowledgeBase.get(key);
            }
        }

        return "Sorry, I didn't understand that. Can you please rephrase?";
    }
}
