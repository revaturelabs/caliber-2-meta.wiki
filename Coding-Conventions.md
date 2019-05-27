# Coding Conventions:

1. Write every variable in lowerCamelCase.

2. Make the class names UpperCamelCase.

3. Don't use variable names with shortcuts. Ex:
   *  @Autowirted
      private BatchService bs;  should be,
   *  @Autowirted
      private BatchService batchService; 

4. Name every methods and functions so that they represent that they do. Ex:
   *  if you are getting all trainer from inside a method name it - getAllTrainers() / fetchAllTrainers()
   *  for getting single trainer by id use - getTrainer(int id) / fetchTrainer(int id)

5. Make  the list of the models names plural. Ex:
   *  List<Trainer> trainers = new ArrayList<>();

6. make single models singular. Ex:
   *  Trainer trainer = new Trainer();

Further Documentation: https://google.github.io/styleguide/javaguide.html

