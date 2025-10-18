# **Weaponised Context Engineering**

**Weaponised Context Engineering** is a proactive strategy for guiding AI agents by meticulously engineering their starting environment to compel a desired outcome.

It is the practical application of the principle that it is more effective to constrain an agent's problem space *before* it begins work than to correct its course after it has deviated. This approach moves beyond simple prompting into the realm of environmental design.

## **The Core Problem: The "Vibe Coder"**

A common failure mode when working with coding agents is to provide a vague, conversational prompt and hope for the best. This "vibe coding" approach often fails because it forces the agent to make too many assumptions, leading to a high probability of "Complexity Collapse" or deviation due to "Training Data Gravity."

## **The Solution: Engineering the "Happy Path"**

Weaponised Context Engineering is the antidote. Instead of a vague prompt, the human operator performs the initial, high-level architectural work and presents the agent with a constrained, high-signal starting point.

### **The "Pseudocode Prompt" Pattern**

The most effective pattern for this is the **"Pseudocode Prompt"**:

1. **Create the Structure:** The human creates the necessary file and folder structure for the new feature (e.g., src/features/new-module/index.ts). This immediately anchors the agent in the correct location.  
2. **Write the Specification *as Pseudocode*:** Instead of writing a prompt in the chat interface, the human writes the instructions directly into the target source file as comments or pseudocode.

**Example:**

// File: src/features/new-module/index.ts

/\*\*  
 \* Fetches user data from the API and transforms it for display.  
 \*  
 \* @param userId The ID of the user to fetch.  
 \* @returns A formatted user profile object or null if not found.  
 \*/  
export function getUserProfile(userId: string): UserProfile | null {  
  // TODO: Implement the following logic for the AI agent:  
  // 1\. Construct the API endpoint URL: \`/api/users/{userId}\`.  
  // 2\. Use the \`fetch\` API to make a GET request to the endpoint.  
  // 3\. Handle the case where the response is not ok (e.g., 404), log an error and return null.  
  // 4\. If the response is ok, parse the JSON body.  
  // 5\. Transform the raw API data into the \`UserProfile\` format:  
  //    \- map \`firstName\` and \`lastName\` to a single \`fullName\` property.  
  //    \- convert \`joinDate\` from a string to a Date object.  
  // 6\. Return the transformed UserProfile object.  
}

By embedding the prompt directly within the code as a structured set of tasks, we create a high-fidelity context that is almost impossible for the agent to misinterpret.

### **Benefits**

* **Counteracts Substrate Tendencies:** It provides a powerful local context that overrides "Training Data Gravity."  
* **Reduces Complexity:** It breaks a large problem down into a series of small, well-defined tasks.  
* **Creates a Verifiable Specification:** The pseudocode itself is a durable artifact that serves as the blueprint for the agent's work, making review and validation straightforward.