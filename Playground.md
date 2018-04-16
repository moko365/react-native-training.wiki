# React Native Components

```
import { H1 } from 'native-base';

import { 
	View, 
	Text,
	Image
} from 'react-native';

const Hello = () => (
	<View>
		<H1>Hello React</H1>
		<H1>Hello React</H1>
		<Image source={{uri: 'https://facebook.github.io/react/logo-og.png'}}
       style={{width: 100, height: 100}} />
		<Text>In accordance with the ancient traditions of our people, we must first build an app that does nothing except say "Hello world".</Text>
	</View>
);

export default function App() {
	return <Hello />;
}
```