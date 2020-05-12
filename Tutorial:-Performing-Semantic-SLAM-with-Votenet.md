In this tutorial, we will create a solution for Semantic SLAM that uses passive robot actuation and ground-truth localisation. The solution will employ:
* the [BenchBot software stack](https://github.com/roboticvisionorg/benchbot) for easy control of, and interaction with, a simulated robot in a realistic 3D environment
* [Votenet](https://github.com/facebookresearch/votenet), a novel object detector from [Facebook Research](https://github.com/facebookresearch), for 3D object detection in point clouds

At the end, your solution will be able to produce an object-based semantic map (like the one shown below) for any environment available in the BenchBot software stack.

![Sample object-based semantic map](./res/objmap_semantic_slam.png)

The completed solution is available as the "semantic_slam_attempt" example in [BenchBot examples](https://github.com/roboticvisionorg/benchbot_examples).

## Part I: Setting up your Environment

Run through the installation and getting started steps from the [BenchBot software stack README](https://github.com/RoboticVisionOrg/benchbot). BLAH:

1. Clone the BenchBot software stack repository and install the software: 
    ```
    u@pc:~$ git clone https://github.com/roboticvisionorg/benchbot
            ...
    u@pc:~$ benchbot/install
    ```
    The script will detect any known invalid system configurations, and interactively offer to fix detected issues. The installer is idempotent, meaning that you can run it again at any time to complete an unfinished installation, verify the integrity of a current installation, or update an existing installation. Please [open an issue](https://github.com/RoboticVisionOrg/benchbot/issues) if you encounter any issues during installation.

2. Verify success of the installation by running the first scene of the `miniroom` environment with the task settings we will be using for this tutorial:
    ```
    u@pc:~$ benchbot_run --env miniroom:1 --task semantic_slam:passive:ground_truth
    ```
    (remember to use the `-f` flag if you would like to skip the initial check for environments when running environments). At this point, you should see something like the screen below:
    TODO

3. Lastly, confirm your submissions can interact with the simulator by using one of the [examples](https://github.com/roboticvisionorg/benchbot_examples) installed with the software stack (run this script in a separate terminal to `benchbot_run` from above):
    ```
    u@pc:~$ benchbot_submit --native benchbot/examples/hello_passive/hello_passive
    ```
    This simple example steps the robot through each pose in the trajectory provided by passive mode, and exits once the trajectory is complete as shown below:

    TODO

## Part II: Creating a new Semantic SLAM Solution

Now that we have a working installation of the BenchBot software stack, and have verified we can use the provided examples, it is time to start creating our own BenchBot solution. 

1. Firstly, we'll create the simplest BenchBot submission possible. Start by setting up a clean environment for our solution `my_semantic_slam`:

    ```
    u@pc:~$ mkdir my_semantic_slam && cd my_semantic_slam
    ```
    Then, create a new 'Hello World' style python script called `my_semantic_slam` for our solution:
    ```python
    # ~/my_semantic_slam/my_semantic_slam
    
    if __name__ == '__main__':
        print("Welcome to my Semantic SLAM solution!")
    ```
    Miniroom is a small environment, good for quick testing while developing. Execute the following two commands in their own terminal to run the 'Hello World' script against this environment:
    ```
    u@pc:~$ benchbot_run --env miniroom:1 --task semantic_slam:passive:ground_truth
    ```
    ```
    u@pc:~$ benchbot_submit --native python3 ~/my_semantic_slam/my_semantic_slam
    ```
    (note: a shebang with an executable script can be used instead of explicitly run the script with `python3`). As shown below, the script exits immediately after printing the string.

2. Now we will add in [BenchBot API](https://github.com/roboticvisionorg/benchbot_api) interaction to drive the robot through some passive mode poses. We will only be editing our script and re-running it with `benchbot_submit`, so leave the `benchbot_run` command from above running. 

    Adjust our 'Hello World' script from above to attach to the running BenchBot instance using the API:
    ```python
    # ~/my_semantic_slam/my_semantic_slam

    from benchbot_api import BenchBot
    
    if __name__ == '__main__':
        b = BenchBot();
        print("Welcome to my Semantic SLAM solution!")
    ```
    When run with `benchbot_submit` you will see the `BenchBot()` constructor establishes a connection with all of the requirement BenchBot components, blocking until these connections are successfully established. 

    Next, adjust the script to run through 5 steps before quitting:
    ```python
    # ~/my_semantic_slam/my_semantic_slam

    from benchbot_api import BenchBot
    
    if __name__ == '__main__':
        b = BenchBot();
        print("Welcome to my Semantic SLAM solution!")

        for i in range(0,5):
            print("Performing step %d ..." % i)
            obs, result = b.step('move_next')
    ```
    You will notice if you run the example above multiple times, the simulator resets each time a connection is established. The simulator always start from the same initial state, ensuring consistency between trials. 

    TODO

3. We will next use the `result` returned by the `BenchBot.step()` function to drive the robot through every pose in the trajectory, exiting when done. The `result` (described [here](https://github.com/RoboticVisionOrg/benchbot_api#using-the-api-to-communicate-with-a-robot)) can either be `SUCCESS`, `FINISHED`, or `COLLISION`. Adjust the script to perform `'move_next'` steps while the result is `SUCCESS`:
    ```python
    # ~/my_semantic_slam/my_semantic_slam

    from benchbot_api import ActionResult, BenchBot
    
    if __name__ == '__main__':
        b = BenchBot();
        print("Welcome to my Semantic SLAM solution!")

        result = ActionResult.SUCCESS
        while result is ActionResult.SUCCESS:
            print("Performing step ...")
            obs, result = b.step('move_next')
    ```
    Run the script, and watch the robot run through the entire environment. You can even try running it against other environments if you wish by tweaking the `benchbot_run` command.

4. We could continue manually building up our control logic for the semantic slam task, or follow the [OpenAI gym style](https://gym.openai.com/), but writing these same loops over and over often becomes repetitive. The BenchBot API includes an `Agent` class for formalising your 'agent' that solves the task, and a `BenchBot.run()` method executing your agent. So let's refactor the script to use these constructs:
    ```python
    # ~/my_semantic_slam/my_semantic_slam

    from benchbot_api import ActionResult, Agent, BenchBot

    class MyAgent(Agent):
        def is_done(self, action_result):
            return action_result != ActionResult.SUCCESS

        def pick_action(self, observations, action_list):
            return 'move_next', {}

        def save_result(self, filename, empty_results, empty_object_fn):
            pass  # No results to save yet
    
    if __name__ == '__main__':
        print("Welcome to my Semantic SLAM solution!")
        BenchBot(agent=MyAgent()).run()
    ```
    As you can see, once we have an `Agent`, running it over an environment is as simple as a single line! An `Agent` is an abstract class that requires implementations of each of the 3 methods shown above (see what happens if you remove the `save_result` function). Further details on the `Agent` class can be found in the [BenchBot API documentation](https://github.com/roboticvisionorg/benchbot_api). Run the new script to confirm it does exactly the same as above. In the next section, we will use structure provided by our agent to tackle object detection.

## Part III: Using [Votenet](https://github.com/facebookresearch/votenet) for Object Detection

TODO

## Part IV: Creating an Object-based Semantic Map from Detections

TODO
