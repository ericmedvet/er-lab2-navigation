# Hands-on session for the [Evolutionary Robotics](https://medvet.inginf.units.it/teaching/2627-er/) course
This repo contains the sw artifacts useful for reproducing the experiments which would be a decent solution for the hands-on session proposed in the [Evolutionary Robotics](https://medvet.inginf.units.it/teaching/2627-er/), in the last lecture.

## Goal of the activity
Consider the context of the *Roomba-like* robot, i.e., a simulated differential drive robot with two wheels (for which the controller is in charge of setting the rotational speed), a few proximity sensors, a target-distance sensor, and a target-direction sensor.

Suppose you want to answer this *research question*:
> Is the impact of the (increasing) environment complexity the same or different for the tasks of target-reaching and area coverage?

Try to:
1. sketch a **way of presenting a quantitative answer** to the question: ideally, one or more plots
2. sketch the **design of an experiment** useful for collecting the data backing the quantitative answer (i.e., the plot)
3. define **all the details** of the experiments, namely
    - problem/task related parameters and details
    - evolutionary algorithms and its parameters
    - representation
  
Bonus assignment:
- invent a rationale for the research question

## Possible solution

### Requirements
- JDK 25
- Maven 
- Git
- [JGEA](https://github.com/ericmedvet/jgea) 2.8.2-SNAPSHOT

### Step 1: get and build JGEA
For the latter, you can obtain the executable artifact `jgea.jar` (the only artifact you need) this way.
First, clone and build it:
```bash
git clone --branch develop https://github.com/ericmedvet/jgea.git
cd jgea
mvn clean package -U
```

### Step  2: clone this repo
Move to a different folder than the one where you put jgea (as it is already "versioned" by git) and clone this repo:
```bash
git clone https://github.com/ericmedvet/er-lab2-navigation.git
```

### Step 3: run the expperiment
Move inside the er-lab2-navigation you just created, then run this command (assuming you put jgea in `../jgea`): 
```bash
java -jar ../jgea/io.github.ericmedvet.jgea.experimenter/target/jgea.jar -v -nt 16 -f navigation.txt
```

Set the `-nt` parameter (**n**umber of **t**hreads) to a value suitable to your machine.

#### The experiment file
The `navigation.txt` file describes the experiment: what EAs to execute, on what problems, with what parameters, what to save at the end, and what to show while it is running.
Possibly change the values for the `$seeds` and `$nOfEvals` parameters.

More info about the available constructs are visible [here](https://github.com/ericmedvet/jgea/blob/develop/assets/builder-help.md).
