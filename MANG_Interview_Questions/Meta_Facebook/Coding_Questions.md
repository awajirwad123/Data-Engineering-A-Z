# Meta (Facebook) - Coding Interview Questions

## 🏢 Company Overview
- **Coding Focus**: Data structures, algorithms, graph problems, string manipulation
- **Languages**: Python, Java, C++, JavaScript (candidate's choice)
- **Time Limit**: 45-60 minutes per coding round
- **Style**: Live coding with follow-up optimization discussions

---

## 🔴 Senior Level Questions (5+ years)

### **Question 1: Social Network Connection Analysis**
**Difficulty:** 🔴 Senior | **Duration:** 45 minutes | **Frequency:** Very High

**Problem Statement:**
Given a social network represented as a graph, find all users within N degrees of separation from a given user. Optimize for both memory and time complexity when dealing with millions of users.

```python
# Example Input:
# Graph: {
#   "Alice": ["Bob", "Charlie"],
#   "Bob": ["Alice", "David", "Eve"],
#   "Charlie": ["Alice", "Frank"],
#   "David": ["Bob"],
#   "Eve": ["Bob", "Frank"],
#   "Frank": ["Charlie", "Eve"]
# }
# Start: "Alice", N: 2
# Expected Output: ["Bob", "Charlie", "David", "Eve", "Frank"]
```

**Expected Approach:**
- BFS traversal with level tracking
- Optimize for memory using iterative approach
- Handle large graphs with efficient data structures
- Discuss time complexity: O(V + E), space complexity: O(V)

**Follow-up Questions:**
- How would you handle bidirectional connections efficiently?
- How would you optimize for repeated queries on the same graph?
- How would you modify this for weighted connections (close friends vs acquaintances)?
- How would you handle real-time updates to the social graph?

**Meta-Specific Considerations:**
- Social graph size (billions of users)
- Real-time friend recommendation systems
- Privacy considerations for connection analysis

---

### **Question 2: News Feed Ranking Algorithm Implementation**
**Difficulty:** 🔴 Senior | **Duration:** 45 minutes | **Frequency:** High

**Problem Statement:**
Implement a news feed ranking system that takes user posts with engagement metrics and returns a ranked feed based on relevance score, recency, and user preferences.

```python
class Post:
    def __init__(self, id, author, content, timestamp, likes, comments, shares):
        self.id = id
        self.author = author
        self.content = content
        self.timestamp = timestamp
        self.likes = likes
        self.comments = comments
        self.shares = shares

def rank_news_feed(posts, user_preferences, current_time):
    """
    Rank posts for a user's news feed
    
    Args:
        posts: List[Post] - all available posts
        user_preferences: Dict - user's interaction history and preferences
        current_time: int - current timestamp
    
    Returns:
        List[Post] - ranked posts for the news feed
    """
    pass

# Example:
# posts = [Post(...), Post(...), ...]
# user_preferences = {
#     "friends": ["Alice", "Bob"],
#     "interests": ["technology", "sports"],
#     "interaction_history": {"Alice": 0.8, "Bob": 0.6}
# }
```

**Expected Approach:**
- Design scoring function combining multiple factors
- Handle recency decay using exponential or linear functions
- Implement efficient sorting with custom comparators
- Consider edge cases (no posts, identical scores)

**Follow-up Questions:**
- How would you implement A/B testing for different ranking algorithms?
- How would you handle personalization for new users?
- How would you optimize for engagement vs. content diversity?
- How would you detect and prevent spam or low-quality content?

---

### **Question 3: Mutual Friends Detection at Scale**
**Difficulty:** 🔴 Senior | **Duration:** 45 minutes | **Frequency:** High

**Problem Statement:**
Given two users in a social network, find all their mutual friends efficiently. The system should handle billions of users with optimized memory usage.

```python
def find_mutual_friends(user1_friends, user2_friends):
    """
    Find mutual friends between two users
    
    Args:
        user1_friends: Set[str] - user1's friend list
        user2_friends: Set[str] - user2's friend list
    
    Returns:
        Set[str] - mutual friends
    """
    pass

def find_mutual_friends_optimized(graph, user1, user2):
    """
    Optimized version that works with large friend lists
    """
    pass
```

**Expected Approach:**
- Set intersection for basic solution
- Optimize for cases where one user has significantly more friends
- Use iterative approach to avoid loading entire friend lists
- Consider distributed computing for massive graphs

**Follow-up Questions:**
- How would you optimize when one user has 5000 friends and another has 10?
- How would you implement this in a distributed system?
- How would you cache results for frequently accessed user pairs?
- How would you handle privacy settings (hidden friendships)?

---

## 🟡 Mid Level Questions (2-5 years)

### **Question 4: Message Thread Grouping**
**Difficulty:** 🟡 Mid Level | **Duration:** 30 minutes | **Frequency:** High

**Problem Statement:**
Given a list of messages, group them into conversation threads where each thread represents messages between the same set of participants.

```python
class Message:
    def __init__(self, id, sender, recipients, content, timestamp):
        self.id = id
        self.sender = sender
        self.recipients = recipients  # List of recipient IDs
        self.content = content
        self.timestamp = timestamp

def group_messages_into_threads(messages):
    """
    Group messages into conversation threads
    
    Args:
        messages: List[Message]
    
    Returns:
        Dict[str, List[Message]] - thread_id -> list of messages
    """
    pass
```

**Expected Approach:**
- Create unique thread identifier from participants
- Use sorting to handle participant order
- Group messages by thread identifier
- Sort messages within threads by timestamp

**Follow-up Questions:**
- How would you handle group conversations with changing participants?
- How would you optimize for real-time message grouping?
- How would you handle message deletion and thread updates?

---

### **Question 5: Friend Suggestion Algorithm**
**Difficulty:** 🟡 Mid Level | **Duration:** 30 minutes | **Frequency:** Medium

**Problem Statement:**
Implement a friend suggestion algorithm that recommends potential friends based on mutual connections and shared interests.

```python
def suggest_friends(user_id, social_graph, user_interests, max_suggestions=10):
    """
    Suggest potential friends for a user
    
    Args:
        user_id: str - target user
        social_graph: Dict[str, List[str]] - adjacency list representation
        user_interests: Dict[str, List[str]] - user -> interests mapping
        max_suggestions: int - maximum number of suggestions
    
    Returns:
        List[Tuple[str, float]] - (user_id, score) sorted by score
    """
    pass
```

**Expected Approach:**
- Calculate mutual friend count
- Score based on shared interests
- Combine multiple factors into overall score
- Exclude existing friends and the user themselves

**Follow-up Questions:**
- How would you incorporate other factors like geographic proximity?
- How would you ensure diversity in friend suggestions?
- How would you handle privacy preferences in suggestions?

---

## 🟢 Entry Level Questions (0-2 years)

### **Question 6: Valid Parentheses for Facebook Posts**
**Difficulty:** 🟢 Entry Level | **Duration:** 20 minutes | **Frequency:** Medium

**Problem Statement:**
Validate that parentheses, brackets, and braces are properly balanced in Facebook post content.

```python
def is_valid_post_formatting(post_content):
    """
    Check if brackets/parentheses are properly balanced
    
    Args:
        post_content: str - the post content to validate
    
    Returns:
        bool - True if properly balanced, False otherwise
    """
    pass

# Examples:
# is_valid_post_formatting("Hello (world)!") -> True
# is_valid_post_formatting("Check this [link](url)") -> True
# is_valid_post_formatting("Invalid (post]") -> False
```

**Expected Approach:**
- Use stack data structure
- Map closing brackets to opening brackets
- Handle empty string and edge cases

**Follow-up Questions:**
- How would you extend this to handle nested formatting?
- How would you provide meaningful error messages?
- How would you handle escaped characters?

---

### **Question 7: Find Popular Hashtags**
**Difficulty:** 🟢 Entry Level | **Duration:** 20 minutes | **Frequency:** High

**Problem Statement:**
Given a list of Facebook posts, find the top K most popular hashtags.

```python
def find_top_hashtags(posts, k):
    """
    Find the top K most popular hashtags
    
    Args:
        posts: List[str] - list of post contents
        k: int - number of top hashtags to return
    
    Returns:
        List[Tuple[str, int]] - (hashtag, count) sorted by count descending
    """
    pass

# Example:
# posts = [
#     "Loving this weather! #sunny #beautiful #nature",
#     "Great day at the beach #sunny #vacation #fun",
#     "Working from home #productivity #tech #coding"
# ]
# find_top_hashtags(posts, 3) -> [("#sunny", 2), ("#beautiful", 1), ("#nature", 1)]
```

**Expected Approach:**
- Use regular expressions to extract hashtags
- Count occurrences using dictionary or Counter
- Use heap or sorting for top K elements

**Follow-up Questions:**
- How would you handle case sensitivity in hashtags?
- How would you optimize for streaming data (real-time posts)?
- How would you handle hashtags with special characters?

---

## 💻 SQL & Data Manipulation Questions

### **Question 8: Daily Active Users Analysis**
**Difficulty:** 🟡 Mid Level | **Duration:** 25 minutes | **Frequency:** Very High

**Problem Statement:**
Write SQL queries to analyze user engagement patterns from Facebook's user activity logs.

```sql
-- Table Schema:
-- user_activities (user_id, activity_type, timestamp, metadata)
-- users (user_id, registration_date, country, age_group)

-- Query 1: Find daily active users for the last 7 days
-- Query 2: Calculate user retention rate (users active today who were also active 7 days ago)
-- Query 3: Find the top 5 countries by user engagement (average activities per user per day)
```

**Expected Approach:**
- Use window functions for retention calculations
- Aggregate functions for daily metrics
- JOIN operations between tables
- Date manipulation functions

**Follow-up Questions:**
- How would you optimize these queries for billions of records?
- How would you handle time zones in global analysis?
- How would you modify for real-time analytics?

---

### **Question 9: Friend Network Growth Analysis**
**Difficulty:** 🟡 Mid Level | **Duration:** 25 minutes | **Frequency:** High

**Problem Statement:**
Analyze the growth of Facebook's social network using friendship data.

```sql
-- Table Schema:
-- friendships (user1_id, user2_id, friendship_date)
-- users (user_id, registration_date, country)

-- Query 1: Calculate monthly new friendship formation
-- Query 2: Find users with the most new friends in the last month
-- Query 3: Analyze friendship patterns by user registration cohorts
```

**Expected Approach:**
- Use DATE functions for temporal analysis
- Self-joins for bidirectional relationships
- Cohort analysis with registration dates
- Ranking functions for top users

---

## 💡 Meta Coding Interview Tips

### **Technical Preparation:**
1. **Graph Algorithms**: BFS, DFS, shortest path, connected components
2. **String Processing**: Pattern matching, text analysis, parsing
3. **Hash Tables**: Efficient lookups and counting problems
4. **Heap/Priority Queue**: Top-K problems, ranking systems
5. **Dynamic Programming**: Optimization problems

### **Meta-Specific Focus:**
- **Social Graph Problems**: Connections, mutual friends, recommendations
- **Content Analysis**: Text processing, ranking, filtering
- **Scale Considerations**: Billions of users, real-time processing
- **System Integration**: How your algorithm fits into larger systems

### **Interview Strategy:**
1. **Clarify Requirements**: Ask about scale, constraints, edge cases
2. **Start Simple**: Basic solution first, then optimize
3. **Think Aloud**: Explain your reasoning throughout
4. **Consider Edge Cases**: Empty inputs, large datasets, invalid data
5. **Optimize**: Discuss time/space complexity improvements

### **Common Patterns:**
- **Social Graph Traversal**: BFS/DFS for connection analysis
- **Content Ranking**: Sorting with custom comparators
- **Real-time Processing**: Streaming algorithms and data structures
- **Text Analysis**: Regular expressions and string manipulation

### **Red Flags to Avoid:**
- Not considering Facebook's scale (billions of users)
- Ignoring real-time requirements
- Not optimizing for memory usage
- Missing edge cases in social network scenarios
- Poor code organization and readability

---

## 📊 Question Categories & Frequency

| **Category** | **Frequency** | **Typical Difficulty** | **Time Allocation** |
|---|---|---|---|
| Social Graph Problems | Very High | Mid-Senior | 30-45 min |
| Content Processing | High | Entry-Mid | 20-30 min |
| System Algorithm Design | High | Senior | 45-60 min |
| SQL Data Analysis | High | Mid | 25-35 min |
| String/Text Processing | Medium | Entry-Mid | 20-30 min |
| Ranking/Recommendation | Medium | Mid-Senior | 30-45 min |

**Most Important:** Master graph algorithms and social network analysis. Understanding Facebook's specific challenges around scale, real-time processing, and user engagement is crucial for success.

**Success Tip:** Practice implementing algorithms that work with Facebook's scale. Always consider how your solution would handle billions of users and real-time updates. Study Facebook's engineering blog for insights into their technical challenges and solutions.
