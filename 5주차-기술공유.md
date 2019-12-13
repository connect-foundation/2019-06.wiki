# HOC(Higher-Order Components)
컴포넌트 로직을 재사용하기 위한 고급 기술. 명확히 말하자면 HOC는 컴포넌트를 받아 Wrapping후 새로운 컴포넌트를 반환하는 함수입니다.

리액트에서 컴포넌트는 재사용될 수 있는 코드이다. 하지만, 어떤 패턴들은 전통적인 요소들에 직접적으로 맞지 않는다는 것을 알게 될 것입니다.

예를 들어보겠습니다. 

다음 CommentList 컴포넌트는 외부 데이터로 부터 comments를 렌더링 합니다.
```javascript
class CommentList extends React.Component {
  constructor(props) {
    super(props);
    this.handleChange = this.handleChange.bind(this);
    this.state = {
      // "DataSource" is some global data source
      comments: DataSource.getComments()
    };
  }

  componentDidMount() {
    // Subscribe to changes
    DataSource.addChangeListener(this.handleChange);
  }

  componentWillUnmount() {
    // Clean up listener
    DataSource.removeChangeListener(this.handleChange);
  }

  handleChange() {
    // Update component state whenever the data source changes
    this.setState({
      comments: DataSource.getComments()
    });
  }

  render() {
    return (
      <div>
        {this.state.comments.map((comment) => (
          <Comment comment={comment} key={comment.id} />
        ))}
      </div>
    );
  }
}
```

그리고 하나의 블로그 글을 subscribing하고 있는 컴포넌트를 작성해보면 비슷한 패턴을 가지고 있는 것을 볼 수 있습니다.
```
class BlogPost extends React.Component {
  constructor(props) {
    super(props);
    this.handleChange = this.handleChange.bind(this);
    this.state = {
      blogPost: DataSource.getBlogPost(props.id)
    };
  }

  componentDidMount() {
    DataSource.addChangeListener(this.handleChange);
  }

  componentWillUnmount() {
    DataSource.removeChangeListener(this.handleChange);
  }

  handleChange() {
    this.setState({
      blogPost: DataSource.getBlogPost(this.props.id)
    });
  }

  render() {
    return <TextBlock text={this.state.blogPost} />;
  }
}
```

`CommentList`와 `BlogPost`는 일치하지 않지만 서로 비슷한 실행 로직을 가지고 있습니다.
- mount시 DataSource에 change listener 등록
- listener안에서는 데이터가 변경되었을 때 setState를 호출
- unmout시 change listner 제거 

앱이 커질 수록 Datasource를 구독하고 setState를 호출하는 컴포넌트가 많아질 수 있습니다. 이를 추상화하여 많은 컴포넌트를 사용하게 만들 수 있습니다. Higher-Order Component의 장점이 여기있습니다.

`CommentList`, `BlogPost`와 같이 `DataSource`를 subscribe하는 component를 생성하는 function를 만들어 봅시다.
```javascript
const CommentListWithSubscription = withSubscription(
  CommentList,
  (DataSource) => DataSource.getComments()
);

const BlogPostWithSubscription = withSubscription(
  BlogPost,
  (DataSource, props) => DataSource.getBlogPost(props.id)
);
```
첫번째 파라미터는 감쌀 컴포넌트이며 두번째 파라미터는 `DataSource`에서 데이터를 받아오는 함수입니다.

```javascript
// This function takes a component...
function withSubscription(WrappedComponent, selectData) {
  // ...and returns another component...
  return class extends React.Component {
    constructor(props) {
      super(props);
      this.handleChange = this.handleChange.bind(this);
      this.state = {
        data: selectData(DataSource, props)
      };
    }

    componentDidMount() {
      // ... that takes care of the subscription...
      DataSource.addChangeListener(this.handleChange);
    }

    componentWillUnmount() {
      DataSource.removeChangeListener(this.handleChange);
    }

    handleChange() {
      this.setState({
        data: selectData(DataSource, this.props)
      });
    }

    render() {
      // ... and renders the wrapped component with the fresh data!
      // Notice that we pass through any additional props
      return <WrappedComponent data={this.state.data} {...this.props} />;
    }
  };
}
```

HOC은 입력된 컴포넌트를 수정하지 않으며 행동을 복사하기 위해 상속하지도 않습니다. 

단지 original 컴포넌트를 container 컴포넌트로 감싼 컴포넌트입니다. HOC은 순수함수이며 side-effect가 없습니다.

wrapped 컴포넌트는 렌더링을 하기 위해 새로운 prop(data)와 함께 container의 모든 props를 받으며 HOC은 어떻게, 왜 data를 사용하는지 생각하지 않아도 됩니다. 또한 wrapped 컴포넌트는 data가 어떻게 왔는지 생각하지 않아도 됩니다.