<h1>
  <span class="headline">Deployment & Airflow: Automating Agent Workflows</span>
  <span class="subhead">Prefect Environment Setup</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to set up Prefect in Google Colab and understand the basic decorators for creating workflow tasks and flows.

## Part 3: Setting Up Your Workflow Environment

Let's set up our environment for building automated agent workflows. We'll install Prefect and the necessary tools to create and visualize DAGs in Colab.

### Cell 1: Install Dependencies

This cell installs all the required Python packages for workflow orchestration and visualization.

```python
# Run this cell to install all necessary libraries
print("--- Installing workflow orchestration libraries... ---")
!pip install -q prefect graphviz
!apt-get -qq install graphviz > /dev/null 2>&1
print("Libraries installed successfully.")
```

### Understanding the Dependencies

Let's break down what each library does:

- **`prefect`**: Modern workflow orchestration framework with Python-native approach
- **`graphviz`**: Graph visualization library for creating DAG diagrams
- **System graphviz**: Required for rendering graph visualizations in Colab

### Cell 2: Import and Setup

Here we import the libraries we'll need and understand the core decorators.

```python
from prefect import flow, task
import graphviz
from IPython.display import Image, display
import random

print("✅ Prefect environment setup complete.")
print("Key decorators available:")
print("  @task - Converts functions into trackable workflow steps")
print("  @flow - Defines the overall workflow orchestration")
```

### Understanding Prefect Decorators

#### The `@task` Decorator

When you add `@task` to a function, Prefect transforms it into a workflow component that:
- **Tracks execution**: Records when it starts, succeeds, or fails
- **Enables retries**: Can automatically retry on failure
- **Provides caching**: Can skip re-execution if inputs haven't changed
- **Supports parallel execution**: Can run alongside other independent tasks

Example:
```python
@task
def fetch_data(query: str) -> dict:
    """This becomes a trackable workflow step."""
    return {"data": f"Results for {query}"}
```

#### The `@flow` Decorator

When you add `@flow` to a function, it becomes a workflow orchestrator that:
- **Manages task dependencies**: Ensures tasks run in the correct order
- **Handles data flow**: Passes outputs from one task to inputs of another
- **Provides monitoring**: Tracks overall workflow progress
- **Enables scheduling**: Can be scheduled to run at specific times

Example:
```python
@flow
def my_workflow():
    """This orchestrates the entire workflow."""
    data = fetch_data("user query")
    return process_data(data)
```

### Basic Workflow Pattern

Here's the fundamental pattern we'll use throughout this module:

```python
@task
def step_one():
    return "output from step 1"

@task  
def step_two(input_data):
    return f"processed {input_data}"

@flow
def simple_workflow():
    result1 = step_one()
    result2 = step_two(result1)
    return result2
```

### Key Concepts for Agent Workflows

When building agent workflows, you typically have these types of tasks:

1. **Trigger Tasks**: Receive user queries or external events
2. **Context Tasks**: Fetch data from databases, APIs, or knowledge bases
3. **Processing Tasks**: Run your AI agent logic
4. **Output Tasks**: Store results, send notifications, or trigger other systems

### Benefits Over Simple Scripts

Traditional approach:
```python
# Everything in one function - hard to track, retry, or optimize
def handle_user_query():
    query = get_query()
    context = fetch_context(query)
    result = run_agent(context, query)
    save_result(result)
```

Workflow approach:
```python
@task
def get_query():
    # Trackable, retryable step
    pass

@task
def fetch_context(query):
    # Can retry independently if database is temporarily down
    pass

@task
def run_agent(context, query):
    # Can be monitored for performance
    pass

@flow
def agent_workflow():
    # Orchestrates everything with clear dependencies
    query = get_query()
    context = fetch_context(query)
    result = run_agent(context, query)
    return result
```

### Error Handling and Retries

One of the biggest advantages of workflow orchestration is robust error handling:

```python
@task(retries=3, retry_delay_seconds=60)
def call_external_api():
    """This task will retry up to 3 times if it fails."""
    # API call that might fail due to network issues
    pass
```

## Summary

With this setup complete, our Colab environment is ready for workflow orchestration. We have:
- ✅ Installed Prefect for workflow management
- ✅ Set up visualization tools for DAG diagrams  
- ✅ Understood the core `@task` and `@flow` decorators
- ✅ Learned the fundamental patterns for agent workflows

In the next section, we'll build a complete agent workflow with conditional branching and visualization!
