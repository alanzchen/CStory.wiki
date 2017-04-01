# CStory Developing Reference

## Classes

The information about each class we defined. (variables, functions, relationships)

### Class: Story

> TODO: Story Manager

1. Used to store the whole content of a story
2. decide what and when to return based on the reply

```c++
class Story {
private:
    std::string story_id;
    std::vector<std::tuple<std::string, std::string>> scenarios;
    int read_snr();

public:
    Story(std::istream is);
    int process_session(session *session);
};
```

### Class: Session

1. Used to manage a session.
2. Store the status of each variables of this session.
3. once a reply was received, the session should handle it and generate messages.

#### Variables:

```c++
class session {
private:
    std::string session_id;
    std::string story_id;
    std::map<std::string, bool> status;
public:
    int handle_msg(message m);
    int on_replied(std::string choice);
};

```



### Class: Message

1. Used to store the messages created by sessions and ready to be sent to users
2. Will be put in a prior queue by session

#### Methods: 

````c++
class message {
private:
    std::string session_id;
    std::string content;
public:
    std::tm timestamp;
    std::string get_content();
    std::string get_session_id();
};
````
