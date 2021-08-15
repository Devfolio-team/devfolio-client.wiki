스타일드 컴포넌트내에 props를 전달할때는 $을 붙혀서 사용해줍니다.
하지만 컴포넌트를 밖에서 사용할때는 $빼서 사용할 수 있게끔 설계해줍니다.

관련 문서: https://discord.com/channels/@me/770954418873958401/831850717827563540

스타일드 컴포넌트가 아닌 SVG태그 같은 경우는 기본적으로 width와 height 어트리뷰트가 존재하기 때문에 예외사항으로 취급합니다.

간단 예시
```javascript
// 컴포넌트를 외부에서 사용할땐 달러표시($)없이 사용하려고 하기때문에 props를 받아올땐 모두 달러표시($)를 붙히지 않습니다.
const MyComponent = ({ width, onClick, ...restProps }) => {
  // onClick은 스타일 관련된 props가 아니기 때문에 달러표시($)를 붙히지 않습니다.
  // width는 스타일 관련된 props이기 때문에 달러표시($)를 붙혀줍니다.
  return <StyledMyComponent $width={width} onClick={onClick} {...restProps} />
}
```  

추가로 styled-component에서 props를 조회할때 css함수를 이용하여 구조분해 할당 후 사용해줍니다. 
간단 예시  
```javascript
const StyledAnchor = styled.a`
  ${({ $display, $color, $fontSize }) => css`
    display: ${$display};
    color: ${$color};
    font-size: ${$fontSize}rem;
  `}
`;
```

상세 예시  
```javascript
const StyledAnchor = styled.a`
  ${({ $display, $color, $fontSize, $margin, $padding, $width, $height }) => css`
    display: ${$display};
    color: ${$color};
    font-size: ${$fontSize}rem;
    margin: ${$margin};
    padding: ${$padding};
    width: ${$width}px;
    height: ${$height}px;
  `}
`;

const Anchor = ({
  href,
  target,
  children,
  display,
  color,
  fontSize,
  margin,
  padding,
  width,
  height,
  ...restProps
}) => {
  return (
    <StyledAnchor
      href={href}
      target={target}
      rel={target === '_blank' ? 'noopener' : null}
      $display={display}
      $color={color}
      $fontSize={fontSize}
      $margin={margin}
      $padding={padding}
      $width={width}
      $height={height}
      {...restProps}
    >
      {children}
    </StyledAnchor>
  );
};

Anchor.defaultProps = {
  target: '_self',
};

Anchor.propTypes = {
  /** Anchor 요소의 css display속성을 설정합니다. */
  display: string,
  /** Anchor 요소를 클릭했을때 이동할 페이지의 url을 설정합니다. */
  href: string,
  /** Anchor요소가 이동하는 url을 기존 페이지에서 이동할것인지, 새로운 페이지를 띄워 이동할것인지 설정합니다. */
  target: string,
  /** Anchor요소의 자식 요소를 넣어줍니다. */
  children: node,
  /** Anchor요소의 글씨 색상을 설정합니다. */
  color: string,
  /** Anchor요소의 글씨 크기를 설정합니다. */
  fontSize: number,
  /** Anchor요소의 바깥여백을 설정합니다. */
  margin: string,
  /** Anchor요소의 안쪽여백을 설정합니다. */
  padding: string,
  /** Anchor요소의 넓이를 설정합니다. */
  width: number,
  /** Anchor요소의 높이를 설정합니다. */
  height: number,
};
```