# Pair

Use a Pair class that extend SimpleEntry for more ease of use in Java Streams


        Map<String, Person> personsById = persons.stream()
                .map(person -> new Pair<>(person.getId(), person))
                .collect(Pair.toMap());

        Map<String, Person> personsByEmailIgnoreDuplicate = persons.stream()
                .map(person -> new Pair<>(person.getEmail(), person))
                .collect(Pair.toMap((p1, p2) -> p1));
        
        Map<Integer, List<Person>> personsByAge = persons.stream()
                .map(person -> new Pair<>(person.getBirthdate(), person))
                .map(pair -> pair.mapKey(date -> calculateAge(date)))
                .collect(Pair.groupingBy());

        Map<Integer, Long> numberOfPersonByAge = persons.stream()
                .map(person -> new Pair<>(person.getBirthdate(), person))
                .map(pair -> pair.mapKey(date -> calculateAge(date)))
                .collect(Pair.counting());

        Map<Integer, Long> numberOfPersonByAgeSorted = persons.stream()
                .map(person -> new Pair<>(person.getBirthdate(), person))
                .map(pair -> pair.mapKey(date -> calculateAge(date)))
                .collect(Pair.counting(() -> new TreeMap<>()));

        String reportNaturalOrder = persons.stream()
                .map(person -> new Pair<>(person.getBirthdate(), person))
                .map(pair -> pair.mapKey(date -> calculateAge(date)))
                .sorted(Pair.comparingByKey())
                .map(pair -> pair.getKey() + "=" + pair.getValue().getId())
                .collect(Collectors.joining(", "));

        String reportReverseOrder = persons.stream()
                .map(person -> new Pair<>(person.getBirthdate(), person))
                .map(pair -> pair.mapKey(date -> calculateAge(date)))
                .sorted(Pair.comparingByKey((k1, k2) -> k2.compareTo(k1)))
                .map(pair -> pair.getKey() + "=" + pair.getValue().getId())
                .collect(Collectors.joining(", "));