<h1>
  <span class="headline">Deployment & Airflow: Automating Agent Workflows</span>
  <span class="subhead">Building Agent DAGs</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to create complex agent workflows with conditional branching, visualization, and understand how these concepts apply to production environments.

## Part 3: Guided Walkthrough—Building a More Complex Agent DAG

We will now build an agent workflow that includes **conditional branching**—a key feature of real-world automation. This demonstrates how different business logic paths can be handled automatically based on the nature of the input.

### Cell 3: Define the Workflow Tasks

We'll define each step of our agent's job as a `@task`. Notice we now have a task to check the query's complexity and two different data ingestion tasks.

```python
@task
def trigger_workflow():
    """Get the initial user query."""
    print("Step 1: Receiving user query...")
    # Randomly choose between a simple query and a complex one for demonstration
    if random.random() > 0.5:
        return {"user_id": 42, "query": "What is the status of ticket T-123?"}
    else:
        return {"user_id": 7, "query": "Generate a summary report of all open tickets."}

@task
def check_query_complexity(event_data: dict) -> bool:
    """Check if the query is simple or requires a complex report."""
    print("Step 2: Checking query complexity...")
    query = event_data.get("query", "").lower()
    is_complex = "report" in query or "summary" in query
    print(f"  -> Query is {'complex' if is_complex else 'simple'}.")
    return is_complex

@task
def get_simple_context(event_data: dict):
    """Fetch context for a simple query."""
    print("Step 3a: Fetching context for a simple query...")
    return {"context": "Ticket T-123 is 'In Progress'."}

@task
def get_complex_report_data(event_data: dict):
    """Fetch and aggregate data for a complex report."""
    print("Step 3b: Aggregating data for a complex report...")
    return {"context": "Aggregated data: 5 open tickets, 3 high-priority."}

@task
def run_agent_logic(context: dict, query: str):
    """Process the query with the given context using an LLM."""
    print(f"Step 4: Processing query: '{query}'")
    return f"Agent Answer: Based on the context '{context['context']}', the response is generated."

@task
def store_results(answer: str):
    """Save the final results."""
    print("Step 5: Saving results to database...")
    return "Success"

@flow(log_prints=True)
def agent_workflow_with_branching():
    """Main workflow orchestrator with conditional logic."""
    event = trigger_workflow()
    is_complex = check_query_complexity(event)
    
    # This is the conditional branch
    if is_complex:
        context = get_complex_report_data(event)
    else:
        context = get_simple_context(event)
        
    answer = run_agent_logic(context, event["query"])
    result = store_results(answer)
    return result

print("✅ Complex workflow with conditional branching defined.")
```

### Understanding the Workflow Structure

Let's break down what makes this workflow powerful:

1. **`trigger_workflow()`**: Simulates receiving a user query or external event
2. **`check_query_complexity()`**: Decision point that determines the workflow path
3. **`get_simple_context()` / `get_complex_report_data()`**: Different data fetching strategies
4. **`run_agent_logic()`**: Core AI processing that works with any context type
5. **`store_results()`**: Final step that saves outputs

The key innovation is the **conditional branching** in the flow function. Based on the query analysis, the workflow automatically chooses the appropriate data gathering strategy.

### Cell 4: Run the Workflow

Now, let's execute the flow. Run this cell multiple times to see how the workflow takes different paths based on the randomly generated query.

```python
print("=== Running Workflow ===")
result = agent_workflow_with_branching()
print(f"\nWorkflow completed with result: {result}")

print("\n" + "="*50)
print("💡 Try running this cell multiple times to see different paths!")
print("   - Simple queries go through 'get_simple_context'")
print("   - Complex queries go through 'get_complex_report_data'")
```

### Expected Output Examples

**Simple Query Path:**
```
Step 1: Receiving user query...
Step 2: Checking query complexity...
  -> Query is simple.
Step 3a: Fetching context for a simple query...
Step 4: Processing query: 'What is the status of ticket T-123?'
Step 5: Saving results to database...

Workflow completed with result: Success
```

**Complex Query Path:**
```
Step 1: Receiving user query...
Step 2: Checking query complexity...
  -> Query is complex.
Step 3b: Aggregating data for a complex report...
Step 4: Processing query: 'Generate a summary report of all open tickets.'
Step 5: Saving results to database...

Workflow completed with result: Success
```

### Cell 5: Visualize the Complex DAG

This cell uses the `graphviz` library to manually draw our new, more complex DAG. This method is stable in Colab and clearly shows the branching logic.

```python
def create_complex_workflow_visualization():
    """Create a clean DAG visualization with branching."""
    g = graphviz.Digraph('complex_workflow', format='png')
    g.attr(rankdir='TB', bgcolor='white', splines='ortho')
    g.attr('node', shape='box', style='rounded,filled', fontname='Arial', fontsize='12')
    
    # Define nodes with colors
    g.node('trigger', '1. trigger_workflow\n(Get User Query)', fillcolor='#E8F4FD')
    g.node('check', '2. check_query_complexity\n(Is it a report?)', shape='diamond', fillcolor='#FFF9C4')
    g.node('simple', '3a. get_simple_context', fillcolor='#E8F5E9')
    g.node('complex', '3b. get_complex_report_data', fillcolor='#E8F5E9')
    g.node('agent', '4. run_agent_logic\n(Call LLM)', fillcolor='#FFF3E0')
    g.node('store', '5. store_results\n(Save to DB)', fillcolor='#FFEBEE')
    
    # Add edges to show dependencies
    g.edge('trigger', 'check')
    g.edge('check', 'simple', label='No')
    g.edge('check', 'complex', label='Yes')
    g.edge('simple', 'agent')
    g.edge('complex', 'agent')
    g.edge('agent', 'store')
    
    # Render and save the image
    g.render('/content/sample_data/complex_workflow_dag', cleanup=True)
    return '/content/sample_data/complex_workflow_dag.png'

# Create and display the visualization
viz_path = create_complex_workflow_visualization()
display(Image(filename=viz_path))
print("\n✓ Complex workflow visualization created successfully!")
```

### Understanding the DAG Visualization

The diagram shows several important concepts:

1. **Sequential Dependencies**: Some tasks must wait for others (1 → 2 → 4 → 5)
2. **Conditional Branching**: Task 2 determines whether 3a or 3b runs
3. **Convergence**: Both 3a and 3b feed into task 4
4. **Color Coding**: Different colors help identify task types
   - Blue: Data input/triggers
   - Yellow: Decision points
   - Green: Data processing
   - Orange: AI/LLM operations
   - Red: Output/storage

## Part 4: Next Steps and Production Concepts

You have now successfully built and visualized a non-linear, automated workflow that mirrors an agent's decision-making process. This is a significant step towards building production-grade AI systems.

### Key Concepts You've Mastered

1. **ReAct to DAG Translation**: Converting abstract reasoning loops into concrete workflow tasks
2. **Task Definition**: Using `@task` to create reusable workflow components
3. **Flow Orchestration**: Using `@flow` to define agent business logic
4. **Conditional Logic**: Implementing branching based on agent reasoning
5. **Visualization**: Creating clear DAG diagrams for workflow understanding
6. **Error Handling**: Understanding how reasoning failures can be isolated and retried

### From Prefect to Apache Airflow

The key concepts you learned here—defining tasks, managing dependencies, and implementing conditional logic—are the universal language of workflow orchestration. They apply directly to enterprise-grade tools like **Apache Airflow**, which you would use in a larger production environment.

In Airflow, the same concepts look like this:

```python
# Prefect (what we used today)
@task
def check_query_complexity():
    pass

@flow
def agent_workflow():
    check_query_complexity()
    
# Airflow (enterprise equivalent)
@dag
def agent_dag():
    complexity_task = PythonOperator(
        task_id='check_query_complexity',
        python_callable=check_query_complexity
    )
```

### Real-World Agent Applications

This workflow pattern is used in production for:

- **Customer Support**: Automatically route and respond to tickets using agent reasoning
- **Data Analysis**: Process different types of queries with appropriate analytical agents
- **Content Generation**: Create different outputs based on content complexity analysis
- **Monitoring Systems**: Handle alerts with appropriate agent-driven escalation paths
- **Research Automation**: Route research queries to specialized knowledge retrieval agents

### Production Deployment Considerations

When moving agent workflows to production, you'd typically:

1. **Add Error Handling**: Robust retry logic and failure notifications for agent failures
2. **Implement Monitoring**: Track agent performance, accuracy, and success rates
3. **Add Scheduling**: Run agent workflows on triggers, schedules, or real-time events
4. **Scale Resources**: Distribute agent tasks across multiple workers or GPU instances
5. **Secure Secrets**: Properly manage API keys, model access, and database credentials

### Enhancement Opportunities

Consider extending this agent workflow with:

- **Parallel Agent Processing**: Run multiple specialized agents simultaneously
- **Dynamic Tool Selection**: Adjust tool choice based on agent confidence scores
- **Result Validation**: Add quality checks and human-in-the-loop approval steps
- **User Feedback Integration**: Incorporate satisfaction ratings to improve agent routing
- **A/B Testing**: Compare different agent reasoning approaches

## Summary

Congratulations! You've successfully built a production-ready agent workflow pattern that demonstrates:

✅ **ReAct Loop Automation**: The reasoning process runs automatically and reliably
✅ **Scalable Agent Architecture**: Easy to add new reasoning paths or specialized agents
✅ **Clear Decision Visualization**: Anyone can understand the agent's decision flow
✅ **Error Isolation**: Individual reasoning steps can fail and retry independently
✅ **Production Concepts**: Patterns that translate directly to enterprise agent systems

**In our final module, we'll put all the pieces from today together in an instructor-led demo, building a complete agent pipeline from RAG to deployment.**

The foundation you've built here—thinking in terms of DAGs, tasks, and flows—is the key to building reliable, scalable agent systems that deliver consistent business value. You now understand how to take the abstract ReAct loop and make it production-ready!
