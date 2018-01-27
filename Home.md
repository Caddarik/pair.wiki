# Pair

Use a Pair class that extend SimpleEntry for more ease of use in Java Streams

    Map<String,Person> personsById = persons.stream()
        .map(p -> new Pair<>(p.getId(),p))
        .collect(Pair.toMap());

    Map<Integer,List<Person>> personsByAge = persons.stream()
        .map(p -> new Pair<>(p.getAge(),p))
        .collect(Pair.groupingBy());

    Map<Integer,Long> numberOfPersonByAge = persons.stream()
        .map(p -> new Pair<>(p.getAge(),p))
        .collect(Pair.counting());

    Map<Integer,Long> numberOfPersonByAgeSorted = persons.stream()
        .map(p -> new Pair<>(p.getAge(),p))
        .collect(Pair.counting(() -> new TreeMap<>()));