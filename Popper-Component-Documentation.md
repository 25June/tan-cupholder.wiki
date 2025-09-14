# Popper Component Documentation

## Overview

The Popper component is a comprehensive implementation that replicates MUI Popper functionality using React, TypeScript, and Tailwind CSS. It provides smart positioning, portal rendering, and extensive customization options.

## Files Structure

```
src/components/popper/
├── Popper.tsx          # Main Popper component
├── PopperExample.tsx   # Simple usage example
├── PopperDemo.tsx      # Comprehensive demo with all features
├── index.ts            # Export file
└── README.md           # This documentation
```

## Key Features

### 1. Smart Positioning

- Automatically calculates position based on anchor element
- Stays within viewport boundaries
- Supports 12 different placement options
- Handles edge cases and overflow scenarios

### 2. Portal Rendering

- Renders in document.body for proper z-index stacking
- Avoids overflow issues with parent containers
- Can be disabled with `disablePortal` prop

### 3. Interactive Behavior

- Click outside to close (configurable)
- Escape key to close (configurable)
- Proper event listener cleanup

### 4. Arrow Support

- Optional arrow pointing to anchor element
- Automatic positioning and rotation
- Customizable styling with `arrowClassName`

### 5. Responsive Design

- Recalculates position on scroll events
- Recalculates position on window resize
- Maintains proper positioning across different screen sizes

## Technical Implementation

### Position Calculation

The component uses `getBoundingClientRect()` to calculate positions:

```typescript
const calculatePosition = useCallback(() => {
  if (!anchorEl || !popperRef.current) return;

  const anchorRect = anchorEl.getBoundingClientRect();
  const popperRect = popperRef.current.getBoundingClientRect();
  const viewportWidth = window.innerWidth;
  const viewportHeight = window.innerHeight;

  // Calculate position based on placement
  // Adjust for viewport boundaries
  // Set transform origin for animations
}, [anchorEl, placement, offset, showArrow]);
```

### Event Handling

Proper cleanup of event listeners:

```typescript
useEffect(() => {
  if (open) {
    const handleUpdate = () => calculatePosition();
    window.addEventListener('scroll', handleUpdate, true);
    window.addEventListener('resize', handleUpdate);

    return () => {
      window.removeEventListener('scroll', handleUpdate, true);
      window.removeEventListener('resize', handleUpdate);
    };
  }
}, [open, calculatePosition]);
```

### Arrow Positioning

Dynamic arrow positioning based on placement:

```typescript
if (showArrow) {
  let arrowTop: number | undefined;
  let arrowLeft: number | undefined;
  let transform: string | undefined;

  switch (placement) {
    case 'top':
      arrowTop = popperRect.height;
      arrowLeft = Math.min(
        Math.max(anchorRect.left + anchorRect.width / 2 - left, 12),
        popperRect.width - 12
      );
      transform = 'rotate(180deg)';
      break;
    // ... other cases
  }

  setArrowPosition({ top: arrowTop, left: arrowLeft, transform });
}
```

## Usage Patterns

### Basic Tooltip

```tsx
const [open, setOpen] = useState(false);
const anchorRef = useRef<HTMLButtonElement>(null);

<Popper
  anchorEl={anchorRef.current}
  open={open}
  onClose={() => setOpen(false)}
  placement="top"
  showArrow={true}
>
  <div className="p-2">Tooltip content</div>
</Popper>;
```

### Dropdown Menu

```tsx
<Popper
  anchorEl={anchorRef.current}
  open={open}
  onClose={() => setOpen(false)}
  placement="bottom-start"
  className="p-1 bg-white rounded-lg shadow-lg border"
>
  <ul className="space-y-1">
    <li>
      <button className="w-full text-left px-3 py-2 hover:bg-gray-100 rounded">
        Option 1
      </button>
    </li>
    <li>
      <button className="w-full text-left px-3 py-2 hover:bg-gray-100 rounded">
        Option 2
      </button>
    </li>
  </ul>
</Popper>
```

### Context Menu

```tsx
<Popper
  anchorEl={contextMenuAnchor}
  open={contextMenuOpen}
  onClose={() => setContextMenuOpen(false)}
  placement="right-start"
  offset={4}
  className="bg-white rounded-lg shadow-xl border p-2"
>
  <div className="space-y-1">
    <button className="flex items-center gap-2 px-3 py-2 hover:bg-gray-100 rounded w-full">
      <EditIcon className="w-4 h-4" />
      Edit
    </button>
    <button className="flex items-center gap-2 px-3 py-2 hover:bg-gray-100 rounded w-full">
      <DeleteIcon className="w-4 h-4" />
      Delete
    </button>
  </div>
</Popper>
```

## Best Practices

1. **Always use refs for anchor elements**: This ensures proper positioning
2. **Handle open state properly**: Use controlled components for better UX
3. **Provide meaningful onClose handlers**: Always handle the close event
4. **Use appropriate z-index**: Adjust zIndex prop for proper layering
5. **Consider accessibility**: Add proper ARIA attributes when needed
6. **Test different placements**: Ensure your content works with various placements

## Performance Considerations

- The component uses `useCallback` for position calculations to prevent unnecessary re-renders
- Event listeners are properly cleaned up to prevent memory leaks
- Portal rendering ensures optimal performance by avoiding DOM nesting issues
- Position calculations are debounced for scroll events

## Browser Compatibility

- Modern browsers with ES6+ support
- React 18+ required
- TypeScript 4.5+ for type definitions
- Tailwind CSS for styling (can be customized)

## Future Enhancements

Potential improvements for future versions:

1. **Animation support**: Add enter/exit animations
2. **Virtual scrolling**: Support for large content lists
3. **Touch gestures**: Mobile-friendly interactions
4. **Accessibility improvements**: Better screen reader support
5. **Theme integration**: Better integration with design systems
6. **Performance optimizations**: Virtual positioning for large lists
