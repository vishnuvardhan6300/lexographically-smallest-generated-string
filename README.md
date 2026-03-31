# lexographically-smallest-generated-string
leetcode problem No:3474

class Solution {
    public String generateString(String str1, String str2) {
        int n = str1.length();
        int m = str2.length();
        int len = n + m - 1;

        char[] word = new char[len];
        boolean[] locked = new boolean[len];

        // Step 0: initialize
        for (int i = 0; i < len; i++) word[i] = '?';

        // Step 1: Apply 'T'
        for (int i = 0; i < n; i++) {
            if (str1.charAt(i) == 'T') {
                for (int j = 0; j < m; j++) {
                    int idx = i + j;
                    if (word[idx] == '?' || word[idx] == str2.charAt(j)) {
                        word[idx] = str2.charAt(j);
                        locked[idx] = true;
                    } else {
                        return ""; // conflict
                    }
                }
            }
        }

        // Step 2: fill remaining with 'a'
        for (int i = 0; i < len; i++) {
            if (word[i] == '?') word[i] = 'a';
        }

        // Step 3: handle 'F'
        for (int i = 0; i < n; i++) {
            if (str1.charAt(i) == 'F') {

                boolean match = true;
                for (int j = 0; j < m; j++) {
                    if (word[i + j] != str2.charAt(j)) {
                        match = false;
                        break;
                    }
                }

                // If equal → break it
                if (match) {
                    boolean changed = false;

                    // try from right to left (better for lexicographically small)
                    for (int j = m - 1; j >= 0; j--) {
                        int idx = i + j;
                        if (!locked[idx]) {
                            // change to smallest different char
                            if (word[idx] == 'a') word[idx] = 'b';
                            else word[idx] = 'a';
                            changed = true;
                            break;
                        }
                    }

                    if (!changed) return ""; // cannot break
                }
            }
        }

        return new String(word);
    }
}