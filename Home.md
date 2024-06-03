## ## Welcome to the Coursera-test wiki!

This project is about the authentication purposes.

```jsx

const Tooltip: React.FC<TooltipProps> = ({ children, style }) => {
    return ReactDOM.createPortal(
        <div
            style={{
                position: "fixed",
                pointerEvents: "none",
                zIndex: 100,
                ...style,
            }}
        >
            {children}
        </div>,
        document.body
    );
};

```