# Pair

Use a Pair class that extend SimpleEntry for more ease of use in Java Streams

        Map<String, Person> personsById = persons.stream()
                .map(p -> new Pair<>(p.getId(), p))
                .collect(Pair.toMap());

        Map<String, Person> personsByEmailIgnoreDuplicate = persons.stream()
                .map(p -> new Pair<>(p.getEmail(), p))
                .collect(Pair.toMap((p1, p2) -> p1));

        Map<Integer, List<Person>> personsByAge = persons.stream()
                .map(p -> new Pair<>(p.getAge(), p))
                .collect(Pair.groupingBy());

        Map<Integer, Long> numberOfPersonByAge = persons.stream()
                .map(p -> new Pair<>(p.getAge(), p))
                .collect(Pair.counting());

        Map<Integer, Long> numberOfPersonByAgeSorted = persons.stream()
                .map(p -> new Pair<>(p.getAge(), p))
                .collect(Pair.counting(() -> new TreeMap<>()));

        String reportNaturalOrder = persons.stream()
                .map(p -> new Pair<>(p.getAge(), p))
                .sorted(Pair.comparingByKey())
                .map(pair -> pair.getKey() + ":" + pair.getValue().getId())
                .collect(Collectors.joining(", "));

        String reportReverseOrder = persons.stream()
                .map(p -> new Pair<>(p.getAge(), p))
                .sorted(Pair.comparingByKey((k1, k2) -> k2.compareTo(k1)))
                .map(pair -> pair.getKey() + ":" + pair.getValue().getId())
                .collect(Collectors.joining(", "));