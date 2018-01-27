# Pair

Use a Pair class that extend SimpleEntry for more ease of use in Java Streams

    Map<String,Person> persons = persons.stream()
        .map(p -> new Pair<>(p.getId(),p))
        .collect(Pair.toMap());

