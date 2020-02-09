### How to work with React Native Components
### Setting Up A New Project
### Working with Core Components
1. View
2. Text
3. TextInput

### Getting Started with Styles
- We can use inline styles. (not much good idea)
- For layouting and positioning elements, React Native uses Flexbox.

### React Native Flexbox Deep Dive
- By default every view uses flexbox in React Native.
- Flexbox uses to organize the elements.

### Inline Styles and StyleSheet Objects
- Inline styles are hard to understand and manage in the future.
- StyleSheet is a class provided by react-native to

<pre><code>const styles = StyleSheet.create({
    screen: {}
});</pre></code>
- can add validation and performance wise better in future
- for wrong syntax throws an error.

### Working with state and events
<Text onClickText={} />
<Button onPress={} />

onClickText event.
onPress event.

Better way to update the state
setCourseGoals(currentGoals => [...currentGoals, enteredGoal]);

than
setCourseGoals([...currentGoals, enteredGoal]);

### Outputting a List of Items
same as react

### Styling List Items
- <Text> has less styling support, so always wrap it inside <View> for styling purpose.

### Making it Scrollable with ScrollView
<ScrollView> - Just wrap content inside ScrollView component.

### A Better List: FlatList
1. ScrollView is a great when you have limited elements but if you have very long list then its not a good choice
2. For such case, we should use <FlatList> component.

<pre><code><FlatList
        data={courseGoals}
        renderItem={itemData => (
          <View style={styles.listItems}>
            <Text>{itemData.item.value}</Text>
          </View>
        )}
      ></FlatList>
</code></pre>

3. In React Native now also supports "id" instead of "key". Try "uid"

### Working with Touchable Components (onPress doesn't work with such components)
<TouchableOpacity /> and there so many component like it with different uses.

### Adding a Modal Overlay
