# Anagram Generator

A web-based application that creates meaningful anagrams from input text with optional theme filtering.

## Features

- **Smart Anagram Generation**: Creates anagrams using valid English words
- **Theme-Based Filtering**: Optional theme input to generate contextually relevant anagrams
- **Multiple Results**: Shows various anagram possibilities ranked by relevance
- **Clean UI**: Modern, responsive interface with smooth animations
- **Real-time Processing**: Fast anagram generation with loading indicators

## Examples

### Example 1
- **Input**: "Donald and Melania Trump"
- **Theme**: "old person"
- **Output**: "Darn! Manipulated old man."

### Example 2
- **Input**: "Eldrick Tiger Woods"
- **Theme**: "girls"
- **Output**: "Wooed, Tricked Girls"

### Example 3
- **Input**: "Britney Spears"
- **Output**: "Presbyterians"

## How to Use

1. Open `index.html` in your web browser
2. Enter letters, words, or a phrase in the first input field
3. Optionally add a theme in the second input field
4. Click "Generate Anagrams" or press Enter
5. View the generated anagrams ranked by relevance and theme matching

## Technical Details

### Algorithm
- Normalizes input by removing spaces and punctuation
- Uses character frequency matching to ensure valid anagrams
- Generates word combinations using a comprehensive English dictionary
- Scores results based on word quality and theme relevance

### Scoring System
- Prefers fewer, longer words over many short words
- Bonus points for theme-related words
- Considers word length and dictionary validity

### Dictionary
The application uses a curated dictionary of common English words, including:
- Common words (articles, prepositions, etc.)
- Action words (verbs)
- Descriptive words (adjectives)
- Nouns (people, places, things)
- Theme-specific words for better matching

## Files

- `index.html` - Main application interface
- `styles.css` - Styling and responsive design
- `script.js` - Core anagram generation logic
- `words.js` - Extended English word dictionary
- `README.md` - This documentation

## Browser Compatibility

Works in all modern browsers including:
- Chrome
- Firefox
- Safari
- Edge

## Future Enhancements

- Larger dictionary for more word combinations
- Advanced theme matching with synonyms
- Export results functionality
- Anagram difficulty levels
- Multi-language support