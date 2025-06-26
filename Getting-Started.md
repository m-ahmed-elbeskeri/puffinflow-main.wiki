# Getting Started with Puffinflow

Let's build your first Puffinflow workflow step by step. We'll start simple and show you the core concepts that make Puffinflow powerful.

## Hello Puffinflow 👋

First, let's create the simplest possible workflow:

```python
import asyncio
from puffinflow import Agent
from puffinflow.decorators import state

# Step 1: Create an agent
agent = Agent("hello-agent")

# Step 2: Define a simple state
@state
async def say_hello(context):
    print("Hello, Puffinflow! 🐧")
    return None

# Step 3: Add the state to our agent
agent.add_state("say_hello", say_hello)

# Step 4: Run it
async def main():
    await agent.run()

if __name__ == "__main__":
    asyncio.run(main())
```

**Output:**
```
Hello, Puffinflow! 🐧
```

### What's happening here?

1. **`Agent("hello-agent")`** - Creates a workflow orchestrator
2. **`@state`** - Marks an async function as a workflow step
3. **`context`** - A shared data container (we'll use this next)
4. **`agent.add_state()`** - Registers the function with the agent
5. **`agent.run()`** - Executes the workflow

---

## Step 2: Sharing Data Between States

Now let's create multiple states that pass data to each other:

```python
import asyncio
from puffinflow import Agent
from puffinflow.decorators import state

agent = Agent("data-sharing-agent")

@state
async def create_message(context):
    print("📝 Creating message...")
    # Put data into the shared context
    context.set_variable("message", "Hello from Puffinflow!")
    context.set_variable("timestamp", "2024-01-15 10:30:00")
    print("✅ Message created!")

@state  
async def format_message(context):
    print("🎨 Formatting message...")
    # Get data from the shared context
    message = context.get_variable("message")
    timestamp = context.get_variable("timestamp")
    
    formatted = f"[{timestamp}] {message}"
    context.set_variable("formatted_message", formatted)
    print("✅ Message formatted!")

@state
async def display_message(context):
    print("📺 Displaying message...")
    # Get the final formatted message
    final_message = context.get_variable("formatted_message")
    print(f"🎉 {final_message}")

# Add all states (they'll run in the order they were added)
agent.add_state("create_message", create_message)
agent.add_state("format_message", format_message)
agent.add_state("display_message", display_message)

async def main():
    await agent.run()

if __name__ == "__main__":
    asyncio.run(main())
```

**Output:**
```
📝 Creating message...
✅ Message created!
🎨 Formatting message...
✅ Message formatted!
📺 Displaying message...
🎉 [2024-01-15 10:30:00] Hello from Puffinflow!
```

### What's new?

- **`context.set_variable(key, value)`** - Stores data that other states can access
- **`context.get_variable(key)`** - Retrieves data stored by previous states
- States automatically run in order and share data safely

---

## Step 3: Static Dependencies

Let's make the order explicit by declaring which states depend on others:

```python
import asyncio
from puffinflow import Agent
from puffinflow.decorators import state

agent = Agent("dependency-agent")

@state
async def fetch_user_count(context):
    print("👥 Fetching user count...")
    # Simulate fetching data
    await asyncio.sleep(0.5)
    context.set_variable("user_count", 1250)
    print("✅ User count fetched!")

@state  
async def fetch_revenue(context):
    print("💰 Fetching revenue...")
    # Simulate fetching data
    await asyncio.sleep(0.3)
    context.set_variable("revenue", 45000)
    print("✅ Revenue fetched!")

@state
async def calculate_metrics(context):
    print("📊 Calculating metrics...")
    # This state needs BOTH user count and revenue
    user_count = context.get_variable("user_count")
    revenue = context.get_variable("revenue")
    
    revenue_per_user = revenue / user_count
    context.set_variable("revenue_per_user", revenue_per_user)
    print(f"✅ Revenue per user: ${revenue_per_user:.2f}")

@state
async def send_report(context):
    print("📧 Sending report...")
    user_count = context.get_variable("user_count")
    revenue = context.get_variable("revenue")
    revenue_per_user = context.get_variable("revenue_per_user")
    
    print(f"📋 Daily Report:")
    print(f"   👥 Users: {user_count}")
    print(f"   💰 Revenue: ${revenue:,}")
    print(f"   📈 Revenue/User: ${revenue_per_user:.2f}")
    print("✅ Report sent!")

# Add states with explicit dependencies
agent.add_state("fetch_user_count", fetch_user_count)
agent.add_state("fetch_revenue", fetch_revenue)

# This state waits for BOTH data fetching states to complete
agent.add_state("calculate_metrics", calculate_metrics, 
                dependencies=["fetch_user_count", "fetch_revenue"])

# This state waits for metrics to be calculated
agent.add_state("send_report", send_report, 
                dependencies=["calculate_metrics"])

async def main():
    await agent.run()

if __name__ == "__main__":
    asyncio.run(main())
```

**Output:**
```
👥 Fetching user count...
💰 Fetching revenue...
✅ Revenue fetched!
✅ User count fetched!
📊 Calculating metrics...
✅ Revenue per user: $36.00
📧 Sending report...
📋 Daily Report:
   👥 Users: 1250
   💰 Revenue: $45,000
   📈 Revenue/User: $36.00
✅ Report sent!
```

### What's happening?

- **`dependencies=["state1", "state2"]`** - Makes a state wait for others to complete
- `fetch_user_count` and `fetch_revenue` run in parallel (no dependencies)
- `calculate_metrics` waits for both data fetching states
- `send_report` waits for metrics calculation
- Puffinflow figures out the optimal execution order automatically

---

## Step 4: Dynamic Flow Control

Here's where Puffinflow gets really powerful - you can **return state names** from functions to control what runs next:

```python
import asyncio
from puffinflow import Agent
from puffinflow.decorators import state

agent = Agent("dynamic-flow-agent")

@state
async def check_user_type(context):
    print("🔍 Checking user type...")
    
    # Simulate checking user data
    user_type = "premium"  # Could be "basic" or "premium"
    context.set_variable("user_type", user_type)
    
    print(f"👤 User type: {user_type}")
    
    # Return different next states based on user type
    if user_type == "premium":
        return "premium_flow"
    else:
        return "basic_flow"

@state
async def premium_flow(context):
    print("⭐ Running premium user flow...")
    context.set_variable("features", ["advanced_analytics", "priority_support", "custom_reports"])
    return "send_welcome"  # Both flows lead to the same next state

@state  
async def basic_flow(context):
    print("👋 Running basic user flow...")
    context.set_variable("features", ["basic_analytics", "standard_support"])
    return "send_welcome"  # Both flows lead to the same next state

@state
async def send_welcome(context):
    print("📧 Sending welcome message...")
    user_type = context.get_variable("user_type")
    features = context.get_variable("features")
    
    print(f"✉️ Welcome {user_type} user! Your features: {', '.join(features)}")

# Add states - notice no explicit dependencies needed!
agent.add_state("check_user_type", check_user_type)
agent.add_state("premium_flow", premium_flow)
agent.add_state("basic_flow", basic_flow)
agent.add_state("send_welcome", send_welcome)

async def main():
    await agent.run()

if __name__ == "__main__":
    asyncio.run(main())
```

**Output:**
```
🔍 Checking user type...
👤 User type: premium
⭐ Running premium user flow...
📧 Sending welcome message...
✉️ Welcome premium user! Your features: advanced_analytics, priority_support, custom_reports
```

### Multiple Next States

You can even return a **list** of state names to trigger multiple parallel flows:

```python
import asyncio
from puffinflow import Agent
from puffinflow.decorators import state

agent = Agent("parallel-flow-agent")

@state
async def process_order(context):
    print("📦 Processing order...")
    
    order_data = {
        "order_id": "ORD-123",
        "items": ["laptop", "mouse"],
        "total": 1299.99
    }
    context.set_variable("order", order_data)
    
    print("✅ Order processed!")
    
    # Trigger multiple parallel workflows
    return ["send_confirmation", "update_inventory", "process_payment"]

@state
async def send_confirmation(context):
    print("📧 Sending confirmation email...")
    order = context.get_variable("order")
    print(f"✉️ Confirmation sent for order {order['order_id']}")

@state
async def update_inventory(context):
    print("📋 Updating inventory...")
    order = context.get_variable("order")
    print(f"📦 Reduced inventory for {len(order['items'])} items")

@state
async def process_payment(context):
    print("💳 Processing payment...")
    order = context.get_variable("order")
    print(f"💰 Charged ${order['total']}")

# Add all states
agent.add_state("process_order", process_order)
agent.add_state("send_confirmation", send_confirmation)
agent.add_state("update_inventory", update_inventory)
agent.add_state("process_payment", process_payment)

async def main():
    await agent.run()

if __name__ == "__main__":
    asyncio.run(main())
```

**Output:**
```
📦 Processing order...
✅ Order processed!
📧 Sending confirmation email...
📋 Updating inventory...
💳 Processing payment...
✉️ Confirmation sent for order ORD-123
📦 Reduced inventory for 2 items
💰 Charged $1299.99
```

---

## Step 5: Putting It All Together

Let's build a practical example that combines all the concepts - a smart content processing pipeline:

```python
import asyncio
import random
from puffinflow import Agent
from puffinflow.decorators import state

agent = Agent("smart-content-pipeline")

@state
async def fetch_content(context):
    print("📰 Fetching content from multiple sources...")
    await asyncio.sleep(0.5)  # Simulate API calls
    
    # Mock content data
    content_items = [
        {"type": "article", "title": "AI Trends 2024", "text": "AI is revolutionizing...", "source": "tech_blog"},
        {"type": "video", "title": "Python Tutorial", "duration": 1200, "source": "youtube"},
        {"type": "article", "title": "Climate Change", "text": "Recent studies show...", "source": "news_site"}
    ]
    
    context.set_variable("raw_content", content_items)
    print(f"✅ Fetched {len(content_items)} content items")

@state
async def analyze_content(context):
    print("🔍 Analyzing content...")
    content_items = context.get_variable("raw_content")
    
    # Simulate content analysis
    analysis = {
        "total_items": len(content_items),
        "articles": len([c for c in content_items if c["type"] == "article"]),
        "videos": len([c for c in content_items if c["type"] == "video"]),
        "needs_processing": []
    }
    
    # Determine what needs processing
    for item in content_items:
        if item["type"] == "article" and len(item["text"]) > 100:
            analysis["needs_processing"].append("text_processing")
        elif item["type"] == "video" and item["duration"] > 600:
            analysis["needs_processing"].append("video_processing")
    
    context.set_variable("content_analysis", analysis)
    
    # Dynamic routing based on analysis
    if analysis["articles"] > 0 and "text_processing" in analysis["needs_processing"]:
        if analysis["videos"] > 0 and "video_processing" in analysis["needs_processing"]:
            # Both types need processing
            return ["process_articles", "process_videos"]
        else:
            # Only articles need processing
            return "process_articles"
    elif analysis["videos"] > 0 and "video_processing" in analysis["needs_processing"]:
        # Only videos need processing
        return "process_videos"
    else:
        # Nothing needs heavy processing
        return "generate_summary"

@state
async def process_articles(context):
    print("📝 Processing articles...")
    await asyncio.sleep(0.8)  # Simulate text processing
    
    raw_content = context.get_variable("raw_content")
    articles = [c for c in raw_content if c["type"] == "article"]
    
    # Mock article processing
    for article in articles:
        article["summary"] = f"Summary of {article['title']}"
        article["keywords"] = ["AI", "technology"] if "AI" in article["title"] else ["environment", "science"]
    
    context.set_variable("processed_articles", articles)
    print(f"✅ Processed {len(articles)} articles")
    return "generate_summary"

@state
async def process_videos(context):
    print("🎥 Processing videos...")
    await asyncio.sleep(1.2)  # Simulate video processing
    
    raw_content = context.get_variable("raw_content")
    videos = [c for c in raw_content if c["type"] == "video"]
    
    # Mock video processing
    for video in videos:
        video["transcript"] = f"Auto-generated transcript for {video['title']}"
        video["tags"] = ["tutorial", "programming"] if "Python" in video["title"] else ["general"]
    
    context.set_variable("processed_videos", videos)
    print(f"✅ Processed {len(videos)} videos")
    return "generate_summary"

@state
async def generate_summary(context):
    print("📊 Generating final summary...")
    
    analysis = context.get_variable("content_analysis")
    processed_articles = context.get_variable("processed_articles", [])
    processed_videos = context.get_variable("processed_videos", [])
    
    print(f"\n📋 Content Processing Summary:")
    print(f"   📰 Total items processed: {analysis['total_items']}")
    print(f"   📝 Articles: {len(processed_articles)} processed")
    print(f"   🎥 Videos: {len(processed_videos)} processed")
    
    if processed_articles:
        print("   📝 Article summaries:")
        for article in processed_articles:
            print(f"      • {article['title']}: {article.get('summary', 'No summary')}")
    
    if processed_videos:
        print("   🎥 Video processing:")
        for video in processed_videos:
            print(f"      • {video['title']}: {len(video.get('transcript', ''))} chars transcribed")
    
    print("✅ Summary complete!")

# Add all states to the agent
agent.add_state("fetch_content", fetch_content)
agent.add_state("analyze_content", analyze_content, dependencies=["fetch_content"])
agent.add_state("process_articles", process_articles)
agent.add_state("process_videos", process_videos)
agent.add_state("generate_summary", generate_summary)

async def main():
    print("🚀 Starting smart content pipeline...\n")
    await agent.run()
    print("\n🎉 Pipeline complete!")

if __name__ == "__main__":
    asyncio.run(main())
```

**Sample Output:**
```
🚀 Starting smart content pipeline...

📰 Fetching content from multiple sources...
✅ Fetched 3 content items
🔍 Analyzing content...
📝 Processing articles...
🎥 Processing videos...
✅ Processed 2 articles
✅ Processed 1 videos
📊 Generating final summary...

📋 Content Processing Summary:
   📰 Total items processed: 3
   📝 Articles: 2 processed
   🎥 Videos: 1 processed
   📝 Article summaries:
      • AI Trends 2024: Summary of AI Trends 2024
      • Climate Change: Summary of Climate Change
   🎥 Video processing:
      • Python Tutorial: 42 chars transcribed
✅ Summary complete!

🎉 Pipeline complete!
```

---

## Three Ways to Control Workflow Flow

Puffinflow gives you **three powerful ways** to control how your workflow executes:

### 1. **Sequential Execution** (Default)
States run in the order you add them:
```python
agent.add_state("first", first_function)
agent.add_state("second", second_function)
agent.add_state("third", third_function)
```

### 2. **Static Dependencies**
Explicitly declare what must complete before each state:
```python
agent.add_state("fetch_data", fetch_function)
agent.add_state("process_data", process_function, dependencies=["fetch_data"])
```

### 3. **Dynamic Flow Control**
Return state names from functions to decide what runs next:
```python
@state
async def router_state(context):
    if condition:
        return "path_a"
    else:
        return ["path_b", "path_c"]  # Run multiple states in parallel
```

---

## Key Concepts You've Learned

### 🏗️ **Agent** 
Your workflow orchestrator that manages state execution

### ⚙️ **States**
Async functions decorated with `@state` that do the actual work

### 📦 **Context**
A shared data container that lets states communicate:
- `context.set_variable(key, value)` - Store data
- `context.get_variable(key)` - Retrieve data

### 🔗 **Dependencies**
Tell Puffinflow which states must complete before others:
```python
agent.add_state("state_name", function, dependencies=["other_state"])
```

### 🎯 **Dynamic Routing**
Return state names to control flow dynamically:
- `return "next_state"` - Run one specific state next
- `return ["state1", "state2"]` - Run multiple states in parallel
- `return None` - End this execution path

### 🚀 **Execution Flow**
Puffinflow automatically:
- ✅ Runs states in dependency order
- ✅ Handles parallel execution when possible
- ✅ Manages data sharing safely
- ✅ Routes dynamically based on your return values

---

## What's Next?

Now that you understand the core concepts, you're ready to:

1. **Build your own workflows** with these patterns
2. **Combine static and dynamic flow control** for complex logic
3. **Explore advanced features** like resource management, rate limiting, and checkpoints

The beauty of Puffinflow is that these basic concepts scale to handle incredibly complex workflows. Start simple and grow in complexity as your needs evolve! 🐧

---

**Ready to build something awesome?** These core concepts will take you far. Start with a simple workflow and let Puffinflow handle the orchestration complexity for you!