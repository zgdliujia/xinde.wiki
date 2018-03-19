
`lineStyle: {
                normal:{
                    width:'1',
                }
            },`
这里lineStyle里需要加上normal
`this.setState({
      [name]: value
    });`react中可以直接使用变量改变state中的值
ref={(input) => { this.textInput = input; }}